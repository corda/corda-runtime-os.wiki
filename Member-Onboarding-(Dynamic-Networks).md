This page describes the onboarding process for dynamic members.

## Deploy Corda 5 to Kubernetes
To build and deploy Corda 5 to a Kubernetes cluster, follow the instructions for [Local development with Kubernetes](https://github.com/corda/corda-runtime-os/wiki/Local-development-with-Kubernetes).

Forward the RPC worker port to enable local RPC requests.
```
kubectl port-forward --namespace corda deployment/corda-rpc-worker 8888
```

## Build and upload a CPI
A running MGM is required to onboard members. If you have already followed https://github.com/corda/corda-runtime-os/wiki/MGM-Onboarding you can skip the first two steps here to export a group policy file.

Create a directory to store your files.
```
mkdir ~/Desktop/register-member/
```

Create a GroupPolicy.json by exporting it using the MGM. Copy this file into the directory created in the previous step.
```
curl --insecure -u admin:admin -X GET https://localhost:8888/api/v1/mgm/{mgmsHoldingidentityshorthash}/info > ~/Desktop/register-member/GroupPolicy.json
```

Build the CPI using the corda-cli packaging plugin. See this README.md for more details: https://github.com/corda/corda-runtime-os/tree/release/os/5.0/tools/plugins/package

Alternatively, for testing purposes the following commands can be used to build a simple CPI. It's better to use the plugin described above though.
```
./gradlew testing:cpbs:calculator:build
cp testing/cpbs/calculator/build/libs/calculator-5.0.0.0-SNAPSHOT-package.cpb ~/Desktop/register-member/
cd ~/Desktop/register-member/
zip calculator-5.0.0.0-SNAPSHOT-package.cpb -j ./GroupPolicy.json
```

Upload the CPI.
```
curl --insecure -u admin:admin -F upload=@./calculator-5.0.0.0-SNAPSHOT-package.cpb https://localhost:8888/api/v1/cpi/
```
The returned identifier (e.g. f0a0f381-e0d6-49d2-abba-6094992cef02) is the `CPI ID`, use it below to get the checksum of the CPI.
```
curl --insecure -u admin:admin https://localhost:8888/api/v1/cpi/status/<CPI ID>
```
The result contains the `CPI checksum`. Save this for the next step.

## Create a virtual node for the member
```
curl --insecure -u admin:admin -d '{ "request": { "cpiFileChecksum": "<CPI checksum>", "x500Name": "C=GB, L=London, O=Alice"  } }' https://localhost:8888/api/v1/virtualnode
```
The result contains the `holding identity ID` (e.g. 58B6030FABDD), save this for use in subsequent steps.

## Assign HSM and generate key pairs
Replace `<holding identity ID>` with the ID from the previous step.
```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/hsm/soft/<holding identity ID>/SESSION_INIT
```
```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/keys/<holding identity ID>/alias/sessionAlias/category/SESSION_INIT/scheme/CORDA.ECDSA.SECP256R1
```
The result contains `session key ID` (e.g. 3B9A266F96E2), save this for use in subsequent steps.

```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/hsm/soft/<holding identity ID>/LEDGER
```
```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/keys/<holding identity ID>/alias/ledgerAlias/category/LEDGER/scheme/CORDA.ECDSA.SECP256R1
```
The result contains `ledger key ID` (e.g. 3B9A266F96E2), save this for use in subsequent steps.

## Set up the TLS key pair and certificate
We have to take the same steps that we already did for setting up our MGM to have our locally hosted identities ready for P2P communication. We can re-use the same fake CA that we had created during [MGM Onboarding](https://github.com/corda/corda-runtime-os/wiki/MGM-Onboarding#create-a-fake-ca).

Follow the cluster level instructions for the TLS key pair here: [Create P2P TLS key pair](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#create-p2p-tls-key-pair)

Next, we must create a certificate for the TLS key pair. First create a CSR by following these instructions: [Generating a CSR](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#generating-a-csr)
Then use the fake CA created previously to sign the CSR and create a certificate by following these instructions: [Sign the CSR](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#sign-the-csr)
Then upload this certificate to the Corda cluster: [Upload the certificate](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#upload-the-certificate)

Final step is to configure our virtual node as network participant by following this: [Setup the network](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#setup-the-network)

## Build registration context
> The available names for signature-spec are viewable through `KeysRpcOps`. One of them is used as an example below. 

Replace `<session key ID>` and `<ledger key ID>` with the IDs from the previous step (`Assign HSM and generate key pairs`). Use this block in the next step.
```
{
  "corda.session.key.id": "<session key ID>",
  "corda.ledger.keys.0.id": "<ledger key ID>",
  "corda.ledger.keys.0.signature.spec": "CORDA.ECDSA.SECP256R1",
  "corda.endpoints.0.connectionURL": "localhost:1080",
  "corda.endpoints.0.protocolVersion": "1"
}
```

## Register members

To register a member, run the following command. Replace `<registration context>` with the context block from the previous step.  
Replace `<holding identity ID>` with the ID obtained before.:
```
curl --insecure -u admin:admin -d '{ "memberRegistrationRequest": { "action": "requestJoin", "context": <registration context> } }' https://localhost:8888/api/v1/membership/<holding identity ID>
```
This will send a join request to the MGM, the response should be `SUBMITTED`. 
> Note: If you are using our Swagger UI, the Swagger example for registration context does not match expected. Please use this example:
```
{
  "memberRegistrationRequest":{
    "action":"requestJoin",
    "context": <registration context>
  }
}
```

After the registration, you can use the look up functions provided by the `MemberLookupRpcOps` to make sure that your member can see other members and has `ACTIVE` membership status.
```
curl --insecure -u admin:admin -X GET https://localhost:8888/api/v1/members/<holding identity ID>
```
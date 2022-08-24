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
curl --insecure -u admin:admin -F upload=@<PATH TO CPI> https://localhost:8888/api/v1/cpi/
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
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/keys/<holding identity ID>/alias/<session key alias>/category/SESSION_INIT/scheme/CORDA.ECDSA.SECP256R1
```
The result contains `session key ID` (e.g. 3B9A266F96E2), save this for use in subsequent steps.

```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/hsm/soft/<holding identity ID>/LEDGER
```
```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/keys/<holding identity ID>/alias/<ledger key alias>/category/LEDGER/scheme/CORDA.ECDSA.SECP256R1
```
The result contains `ledger key ID` (e.g. 3B9A266F96E2), save this for use in subsequent steps.

## Set up the TLS key pair and certificate
NOTE: This is only necessary if setting up a member on a new cluster. If you are using the same cluster as the MGM, then it's likely you've already set up the TLS key/certificate for the cluster and it is not necessary to do so again. When using cluster level TLS, it is only necessary to do this once per cluster. The remainder of this section assumes you have not set this up already.

We have to take the same steps that we already did for setting up our MGM to have our locally hosted identities ready for P2P communication. We can re-use the same fake CA that we had created during [MGM Onboarding](https://github.com/corda/corda-runtime-os/wiki/MGM-Onboarding#create-a-fake-ca).

We can create a TLS key pair in the P2P cluster level using the command:
```
curl -k -u admin:admin -X POST -H "Content-Type: application/json" "https://localhost:8888/api/v1/keys/p2p/alias/p2p-TLS/category/TLS/scheme/CORDA.RSA"
```
The endpoint should return the TLS key ID.


Next, we must create a certificate for the TLS key pair. 
First create a CSR. To generate a certificate request, we can run:
```bash
curl -k -u admin:admin  -X POST -H "Content-Type: application/json" -d '{"x500name": "CN=CordaOperator, C=GB, L=London", "certificateRole": "TLS", "subjectAlternativeNames": ["<p2p gateway host>"]}' "https://localhost:8888/api/v1/certificates/p2p/<TLS KEY ID>" > ~/Desktop/register-member/request1.csr
```
Where `<p2p gateway host>` is the host name of the cluster's p2p gateway.

If you inspect the file `request1.csr` you should see something that resembles the following: 
```
-----BEGIN CERTIFICATE REQUEST-----
MIIDkjCCAfwCAQAwLjELMAkGA1UEBhMCR0IxDzANBgNVBAcTBkxvbmRvbjEOMAwG
A1UEAxMFQWxpY2UwggGiMA0GCSqGSIb3DQEBAQUAA4IBjwAwggGKAoIBgQChJ9CW
9bpnlKOg0OkRRSEPuo2CBMY4r9hDqgLPiadHqBh+QcXqZv23ftHDgFl7CnidG9xc
1t8oCcOYSd9SfLTuxINF+eUoBZ5n4Igj210z1kp20bGc31qi7chzNHiLgpDXrh0x
5AItxnHV+/grD4y3FxOxA6M0rGjMHsVWrxytTchEVN1cCEwUXWG0sjO3y4loctln
nBAQyjxo0au1K5r9jzjz8dorkgCALYuSpr4eyjRij+/DuStH9VHcz+XdFz9MlW/B
k4c8VzpqGhXs8w5UagnB81ZOmm+xoQOrELeZ1RPAEqCV8kAOO0xjfpTUIzOqz5bC
U0luWEM0Gw0BsNdrdaQtrpAs0mv3Rmq6pMD6jlXTqJ8NbravrAnP1DMqHZKKMWnU
PEyAuDJB3ndukJfRA03UpRmonvus1UXvheUgRG2f0RIbefvBLUqt+MBucgkUNQmf
qyPuD2XaCcOLfSZ+FTtMg2P2E4l2cAnhmzeGL3kHTvilm3ZWlWBUEfJ4BZ0CAwEA
AaAhMB8GCSqGSIb3DQEJDjESMBAwDgYDVR0PAQH/BAQDAgeAMAsGCSqGSIb3DQEB
DQOCAYEAYtt2Fpgelb81jAEDayLHKISuwRXThGQv3xuZtwxdiC3gWdJbV9H6IWzv
cmlxXUrnaju30eQ/LkB8tzuy++p2fIctO8y8Hiw743hddy6dEd21PxQHsNTAS5Ko
1yikmzzRwT5JwMY+EZDxDxXfYViq0xaZoHPbcr3LmwkipqRnZo4e2i5jUCQjFMYq
ZThLbl1NKHR98O2/akekmlpuGgtLFOLlSHYkZvZY7K1IEkLZAdbo4fhimDDxQg7T
v59nY3SSGbNirFlqz4UfAjKpPyV+UVgRNcFNxJyA6/eL/J8Wedb3zqat2utilLb7
6nicgQ0S3Xb5gPsTUXcsHRuD+FVJG+eJ1qEvh2srIZ57Nnjr9FTy6mqqN4Ln3g31
k9GLOv2kll+tFWjAZEDSRX2VqxkVOlEuKeGXcdrJ2EXz3G444A0wtiTgppwdy9Az
YCOEnQMQQUE3gXBax1UsQwl7M71it1/QuhtsBccLfX6rB8BNldwRibADPD16Y6PY
LwkiaZXc
-----END CERTIFICATE REQUEST-----
```

Then use the fake CA created previously to sign the CSR and create a certificate:
```bash
java -jar ./applications/tools/p2p-test/fake-ca/build/bin/corda-fake-ca-5.0.0.0-SNAPSHOT.jar -m /tmp/ca csr ~/Desktop/register-member/request1.csr
````

This should output the location of the signed certificate. For example, `Wrote certificate to /tmp/ca/request1/certificate.pem`

Then upload this certificate to the Corda cluster. To upload the certificate, run:
```bash
curl -k -u admin:admin -X PUT  -F certificate=@/tmp/ca/request1/certificate.pem -F alias=p2p-tls-cert "https://localhost:8888/api/v1/certificates/p2p"
````

## Configure virtual node as network participant
At this point, the member virtual node must be configured with properties required for P2P messaging. The order is slightly different to MGM onboarding in that for members, we must do this before registering and for MGMs it is the opposite.

```bash
curl -k -u admin:admin -X PUT -d '{"p2pTlsCertificateChainAlias": "p2p-tls-cert", "p2pTlsTenantId": "p2p", "sessionKeyId": "<SESSION KEY ID>"}' "https://localhost:8888/api/v1/network/setup/<holding identity ID>"
```

This will setup the locally hosted identity which is required in order for the P2P messaging to work.
p2pTlsCertificateChainAlias refers to the alias used when importing the TLS certificate.
p2pTlsTenantId refers to the tenant ID under which the TLS cert was stored ("p2p" for cluster level)
sessionKeyId refers to the session key ID previously generated in this guide.

## Build registration context
> The available names for signature-spec are viewable through `KeysRpcOps`. One of them is used as an example below. 

Replace `<session key ID>` and `<ledger key ID>` with the IDs from the previous step (`Assign HSM and generate key pairs`). 
Replace <Endpoint URL> with the endpoint of the p2p gateway. If you are testing in a single cluster this value isn't important so you can set something like `https://localhost:8080`. If you need a multi cluster set up then this will need to be a valid p2p gateway URL. For example, `https://corda-p2p-gateway-worker.corda-cluster-a:8080` where `corda-p2p-gateway-worker` is the name of the p2p gateway k8s service and `corda-cluster-a` is the namespace the corda cluster is deployed within.
Use this block in the next step.
Use this block in the next step.
```
{
  "corda.session.key.id": "<session key ID>",
  "corda.ledger.keys.0.id": "<ledger key ID>",
  "corda.ledger.keys.0.signature.spec": "CORDA.ECDSA.SECP256R1",
  "corda.endpoints.0.connectionURL": "<Endpoint URL>",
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
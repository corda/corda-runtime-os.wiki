This page describes the MGM onboarding process, through which a membership group is created.

## Deploy Corda 5 to Kubernetes
To build and deploy Corda 5 to a Kubernetes cluster, follow the instructions for [Local development with Kubernetes](https://github.com/corda/corda-runtime-os/wiki/Local-development-with-Kubernetes).

Forward the RPC worker port to enable local RPC requests.
```
kubectl port-forward --namespace corda deployment/corda-rpc-worker 8888
```

## Create a fake CA
We need a CA to create certificates. Initially this is just for P2P TLS certificates but in the future this can also be used for session certificates. This root CA certificate in PEM format will need to be included later when onboarding the MGM.

If you have previously done this, there is no need to regenerate. The existing CA is fine to reuse.

To create a fake CA under `/tmp/ca`, we can use these commands:
```bash
./gradlew :applications:tools:p2p-test:fake-ca:appJar
java -jar ./applications/tools/p2p-test/fake-ca/build/bin/corda-fake-ca-5.0.0.0-SNAPSHOT.jar -m /tmp/ca ca
```

Output will be something like `Wrote CA root certificate to /tmp/ca/ca/root-certificate.pem`. You will need to use this again so take note of the file location.

## Build and upload a CPI

Create a directory to store your files.
```
mkdir ~/Desktop/register-mgm/
```

Create GroupPolicy.json in this directory. This is the group policy file specifically for the MGM. It's a bootstrapping policy file which essentially tells the vnode how it syncs and onboards, and that it should generate a new group ID when installed.
```
{
  "fileFormatVersion" : 1,
  "groupId" : "CREATE_ID",
  "registrationProtocol" :"net.corda.membership.impl.registration.dynamic.mgm.MGMRegistrationService",
  "synchronisationProtocol": "net.corda.membership.impl.sync.dynamic.MemberSyncService"
}
```

Build the CPI using the corda-cli packaging plugin. See this `README.md` for more details: https://github.com/corda/corda-runtime-os/tree/release/os/5.0/tools/plugins/package

For an MGM, the CPK/CPB is currently unused so you can use any CPK as a placeholder. The above `README.md` suggests piping the output of the group policy plugin into the CPI command. Currently this will result in a CPI for a static network member. Instead, use the MGM GroupPolicy previously saved.

Upload the CPI.
```
curl --insecure -u admin:admin -F upload=@./flow-worker-dev-5.0.0.0-SNAPSHOT-package.cpb https://localhost:8888/api/v1/cpi/
```
The returned identifier (e.g. f0a0f381-e0d6-49d2-abba-6094992cef02) is the `CPI ID`, use it below to get the checksum of the CPI.
```
curl --insecure -u admin:admin https://localhost:8888/api/v1/cpi/status/<CPI ID>
```
The result contains the `CPI checksum`. Save this for the next step.

## Create a virtual node for the MGM
```
curl --insecure -u admin:admin -d '{ "request": { "cpiFileChecksum": "<CPI checksum>", "x500Name": "C=GB, L=London, O=MGM"  } }' https://localhost:8888/api/v1/virtualnode
```
The result contains the `holding identity ID` (e.g. 58B6030FABDD), save this for use in subsequent steps.

## Assign HSM and generate key pair
Replace `<holding identity ID>` with the ID from the previous step.
```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/hsm/soft/<holding identity ID>/SESSION_INIT

curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/keys/<holding identity ID>/alias/<holding identity ID>/category/SESSION_INIT/scheme/CORDA.ECDSA.SECP256R1
```
The result contains `key ID` (e.g. 3B9A266F96E2), save this for use in subsequent steps.

## Set up the TLS key pair and certificate
Follow the cluster level instructions for the TLS key pair here: [Create P2P TLS key pair](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#create-p2p-tls-key-pair)

Next, we must create a certificate for the TLS key pair. First create a CSR by following these instructions: [Generating a CSR](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#generating-a-csr)
Then use the fake CA created previously to sign the CSR and create a certificate by following these instructions: [Sign the CSR](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#sign-the-csr)
Then upload this certificate to the Corda cluster: [Upload the certificate](https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#upload-the-certificate)

## Build registration context
> Note: At the moment, a separate HSM category for ECDH key is not present. Until support is added - for the purpose of completing this process - the same session initiation key may be specified in both places.  

Replace `<key ID>` with the ID from the previous step. Replace `<TLS CA PEM Certificate>` with the PEM format certificate of the root CA generated earlier. Use this block in the next step.
```
{
  "corda.session.key.id": "<key ID>",
  "corda.ecdh.key.id": "<key ID>",
  "corda.group.protocol.registration": "net.corda.membership.impl.registration.dynamic.member.DynamicMemberRegistrationService",
  "corda.group.protocol.synchronisation": "net.corda.membership.impl.synchronisation.MemberSynchronisationServiceImpl",
  "corda.group.protocol.p2p.mode": "AUTHENTICATION_ENCRYPTION",
  "corda.group.key.session.policy": "Combined",
  "corda.group.pki.session": "NoPKI",
  "corda.group.pki.tls": "Standard",
  "corda.group.tls.version": "1.3",
  "corda.endpoints.0.connectionURL": "localhost:1080",
  "corda.endpoints.0.protocolVersion": "1",
  "corda.group.truststore.tls.0" : "<TLS CA PEM Certificate>"
}
```
Optionally you can set the session certificate trustroot with the property `corda.group.truststore.session.0`, similar to `corda.group.truststore.tls.0`, however when `corda.group.pki.session` is set to `NoPKI` the session certificates are not validated against a session trustroot. At time of writing session certificates are not supported at the P2P level.

## Register MGM
Replace `<registration context>` with the context block from the previous step.  
Replace `<holding identity ID>` with the ID obtained before.
```
curl --insecure -u admin:admin -d '{ "memberRegistrationRequest": { "action": "requestJoin", "context": "<registration context>" } }' https://localhost:8888/api/v1/membership/<holding identity ID>
```

> Note: If you are using our Swagger UI, the Swagger example for registration context does not match expected. Please use this example:
```
{
  "memberRegistrationRequest":{
    "action":"requestJoin",
    "context": <registration context>
  }
}
```

This should return a successful response with status `SUBMITTED`. You can check if your MGM was onboarded successfully by performing a lookup.  
Replace `<holding identity ID>` with the ID obtained before. 
```
curl --insecure -u admin:admin -X GET https://localhost:8888/api/v1/members/<holding identity ID>
```
This will return the MGM's member info, indicating successful registration.

## Configure virtual node as network participant
At this point, the MGM virtual node must be configured with properties required for P2P messaging. This can be done by following this guide:
https://github.com/corda/corda-runtime-os/wiki/Virtual-node-setup-(WIP)#setup-the-network

This will setup the locally hosted identity which is required in order for the P2P messaging to work.


## Export group policy for group
Once the MGM is onboarded by following the above steps, the MGM can export a group policy file with the connection details of the MGM. The following endpoint outputs the full contents of the `GroupPolicy.json` file that should be packaged within the CPI for members.
```
curl --insecure -u admin:admin -X GET https://localhost:8888/api/v1/mgm/{holdingidentityshorthash}/info
```






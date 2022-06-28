# Overview
Use this guide to set up a virtual node.

# WIP
This document is still a work in progress.

# Before you start
Please make sure you installed:
* [cURL](https://curl.se/download.html).
* [jq](https://stedolan.github.io/jq/download/)
* [Java 11](https://www.azul.com/java-setup-salesforce-dataloader/)
* Optional - [OpenSSl](https://www.openssl.org/source/)

Make sure you have a running Corda cluster (for example, follow the guide in [here](Local-development-with-Kubernetes)).
The following steps will assume that the RPC is running on `localhost:8888` with username and password `admin`.

# Create a fake CA
To create a fake CA under `/tmp/ca`, we can use those commands:
```bash
./gradlew :applications:tools:p2p-test:fake-ca:appJar
java -jar ./applications/tools/p2p-test/fake-ca/build/bin/corda-fake-ca-5.0.0.0-SNAPSHOT.jar -m /tmp/ca ca
```

# Build and upload a flow worker CPI
The following command will build and upload the CPI and save its ID to a `CPI_ID` environment variable:
```bash
./gradlew :testing:cpbs:flow-worker-dev:build
echo '' | jq -Rs --arg id $(uuidgen) --rawfile ca_certificate /tmp/ca/ca/root-certificate.pem '{groupId: $id, p2pParameters: {tlsTrustRoots: [$ca_certificate]}}' > /tmp/GroupPolicy.json
zip ./testing/cpbs/flow-worker-dev/build/libs/flow-worker-dev-5.0.0.0-SNAPSHOT-package.cpb  -j /tmp/GroupPolicy.json
CPI_ID=$(curl -k -u admin:admin  -s -F upload=@./testing/cpbs/flow-worker-dev/build/libs/flow-worker-dev-5.0.0.0-SNAPSHOT-package.cpb https://localhost:8888/api/v1/cpi/ | jq -r '.id')
```
TODO: 
1. Add the CA trusted certificates.
2. Change `GroupPolicy.json` format and location.

# Create holding identities
With the CPI uploaded, we can use the `CPI_ID` to create a couple of holding identities. For example, those commands will create Alice with `HOLDING_ID` environment variable:
```bash
CHECKSUM=$(curl -k -u admin:admin  https://localhost:8888/api/v1/cpi/status/$CPI_ID | jq -r '.checksum')
curl -k -u admin:admin -d '{ "request": { "cpiFileChecksum": "'$CHECKSUM'", "x500Name": "CN=Alice, OU=Application, O=R3, L=London, C=GB"  } }' https://localhost:8888/api/v1/virtualnode
sleep 1
HOLDING_ID=$(curl -k -u admin:admin  https://localhost:8888/api/v1/virtualnode | jq -r '.virtualNodes[0].holdingIdentity.id')
```

# Create Session key pair
One can now create a session key pair for one of the identities and store its ID into the `SESSION_KEY_ID` environment variable:
```bash
curl -k -u admin:admin -X POST "https://localhost:8888/api/v1/$HOLDING_ID/hsm/soft?category=SESSION_INIT"
SESSION_KEY_ID=$(curl -k -u admin:admin -X POST -H "Content-Type: application/json" -d '{"alias":"'$(uuidgen)'","hsmCategory":"SESSION_INIT", "scheme": "CORDA.ECDSA.SECP256K1"}' "https://localhost:8888/api/v1/keys/$HOLDING_ID")
```


# Create P2P TLS key pair
## Cluster level:
We can create a TLS key pair in the `P2P` cluster level using the command:
```bash
TLS_ENTITY=p2p
KEY_ID_TLS=$(curl -k -u admin:admin -X POST -H "Content-Type: application/json" -d '{"alias":"'$(uuidgen)'","hsmCategory":"TLS", "scheme": "CORDA.RSA"}' "https://localhost:8888/api/v1/keys/p2p")
```
## node level:
Or alternatively, at the node level, using the command:
```bash
curl -k -u admin:admin -X POST "https://localhost:8888/api/v1/$HOLDING_ID/hsm/soft?category=TLS"
TLS_ENTITY=$HOLDING_ID
KEY_ID_TLS=$(curl -k -u admin:admin -X POST -H "Content-Type: application/json" -d '{"alias":"'$(uuidgen)'","hsmCategory":"TLS", "scheme": "CORDA.RSA"}' "https://localhost:8888/api/v1/keys/$HOLDING_ID")
```

# Generating a CSR
To generate a certificate request, we can run:
```bash
curl -k -u admin:admin  -X POST -H "Content-Type: application/json" -d '{"x500name": "CN=Alice C=Uk", "certificateRole": "TLS"}' "https://localhost:8888/api/v1/certificates/$TLS_ENTITY/$KEY_ID_TLS" > /tmp/request1.csr
```

# Sign the CSR
The CSR can be used to generate a certificate, for example, using the fake CA:
```bash
java -jar ./applications/tools/p2p-test/fake-ca/build/bin/corda-fake-ca-5.0.0.0-SNAPSHOT.jar -m /tmp/ca csr /tmp/request1.csr
````

# Upload the certificate
To upload the certificate, run:
```bash
curl -k -u admin:admin -X PUT  -F certificate=@/tmp/ca/request1/certificate.pem -F alias=alias1 "https://localhost:8888/api/v1/certificates/$TLS_ENTITY"
````
# Setup the network:
Once the certificate has been uploaded, the network setup for the node can be completed by using:
```bash
curl -k -u admin:admin -X PUT -d '{"certificateChainAlias": "alias1", "tlsTenantId": "p2p", "sessionKeyId": "'$SESSION_KEY_ID'"}' "https://localhost:8888/api/v1/network/setup/$HOLDING_ID"
```

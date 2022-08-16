This page describes the onboarding process for static members.

## Deploy Corda 5 to Kubernetes
To build and deploy Corda 5 to a Kubernetes cluster, follow the instructions for [Local development with Kubernetes](https://github.com/corda/corda-runtime-os/wiki/Local-development-with-Kubernetes).

## Create the group policy
Create a directory to store your files.
```
mkdir ~/Desktop/register-member/
```

Build the `mgm` plugin in the [corda-runtime-os](https://github.com/corda/corda-runtime-os) repo using the following command:
```
./gradlew :tools:plugins:mgm:build
```

Build the [corda-cli-plugin-host](https://github.com/corda/corda-cli-plugin-host) repo:
```
./gradlew build
```

Copy `mgm-5.0.0.0-SNAPSHOT.jar` from `corda-runtime-os`:
```
cd tools/plugins/mgm/build/libs
```

To the `corda-cli-plugin-host` repo's `build/plugins` directory. Run the following command to generate your `GroupPolicy` file:
```
./build/generatedScripts/corda-cli.sh mgm groupPolicy --name="C=GB, L=London, O=Alice" --name="C=GB, L=London, O=Bob" --name="C=GB, L=London, O=Charlie" --endpoint-protocol=1 --endpoint="http://localhost:1080" > ~/Desktop/register-member/GroupPolicy.json
```

For more options to generate `GroupPolicy` file follow [this](https://github.com/corda/corda-runtime-os/blob/release/os/5.0/tools/plugins/mgm/README.md) readme.

## Create virtual nodes for the members
Follow the steps outlined in [MGM Onboarding](https://github.com/corda/corda-runtime-os/wiki/MGM-Onboarding) using the _GroupPolicy.json_ created in the previous step to upload a CPI and create virtual nodes for the members. Save the `holding identity ID`s obtained from this step.

## Register members
> The available key schemes are viewable through `KeysRpcOps`. One of them is used as an example in the command below.

To register a member, run the following command (replace `<holding identity ID>` with the ID obtained before):
```
curl --insecure -u admin:admin -d '{ "memberRegistrationRequest": { "action": "requestJoin", "context": { "corda.key.scheme": "CORDA.ECDSA.SECP256R1" } } }' https://localhost:8888/api/v1/membership/<holding identity ID>
```
Run this command for each member defined in the `staticNetwork` section of your _GroupPolicy.json_. 
Perform a lookup to ensure all members have registered successfully and are visible to each other:
```
curl --insecure -u admin:admin -X GET https://localhost:8888/api/v1/members/<holding identity ID>
```


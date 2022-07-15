This page describes the onboarding process for dynamic members.

## Deploy Corda 5 to Kubernetes
To build and deploy Corda 5 to a Kubernetes cluster, follow the instructions for [Local development with Kubernetes](https://github.com/corda/corda-runtime-os/wiki/Local-development-with-Kubernetes).

## Create the group policy
Create a directory to store your files.
```
mkdir ~/Desktop/register-member/
```

Create a GroupPolicy.json as given [here](https://github.com/corda/platform-eng-design/blob/master/core/corda-5/corda-5.0/the-host/group-policy.md#appendix-a-sample-group-policy-for-dynamic-group-without-truncated-data).

## Create virtual nodes for the members
Follow the steps outlined in [MGM Onboarding](https://github.com/corda/corda-runtime-os/wiki/MGM-Onboarding) using the _GroupPolicy.json_ created in the previous step to upload a CPI and create virtual nodes for the members. Save the `holding identity ID`s obtained from this step.

## Assign HSM and generate key pairs
Replace `<holding identity ID>` with the ID from the previous step.
```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/<holding identity ID>/hsm/soft?category=SESSION_INIT
```
```
curl --insecure -u admin:admin -d '{ "alias": "<holding identity ID>", "hsmCategory": "SESSION_INIT", "scheme": "CORDA.ECDSA.SECP256R1" }' https://localhost:8888/api/v1/keys/<holding identity ID>
```
The result contains `session key ID` (e.g. 3B9A266F96E2), save this for use in subsequent steps.

```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/<holding identity ID>/hsm/soft?category=LEDGER
```
```
curl --insecure -u admin:admin -d '{ "alias": "<holding identity ID>", "hsmCategory": "LEDGER", "scheme": "CORDA.ECDSA.SECP256R1" }' https://localhost:8888/api/v1/keys/<holding identity ID>
```
The result contains `ledger key ID` (e.g. 3B9A266F96E2), save this for use in subsequent steps.

## Build registration context
> The available names for signature-spec are viewable through `KeysRpcOps`. One of them is used as an example below. 

Replace `<session key ID>` and `<ledger key ID>` with the IDs from the previous step. Use this block in the next step.
```
{
  "corda.session.key.id": "<session key ID>",
  "corda.ledger.keys.0.id": "<ledger key ID>",
  "corda.ledger.keys.0.signature.spec": "CORDA.ECDSA.SECP256R1",
  "corda.endpoints.0.connectionURL": "localhost:1080",
  "corda.endpoints.0.protocolVersion": "1",
}
```

## Register members

To register a member, run the following command (replace `<holding identity ID>` with the ID obtained before):
```
curl --insecure -u admin:admin -d '{ "memberRegistrationRequest": { "action": "requestJoin", "context": <registration context> } }' https://localhost:8888/api/v1/membership/<holding identity ID>
```
This will send a join request to the MGM. If the request is sent successfully, you should get a `SUBMITTED` response. However, until group policy export from MGM is available, we are using a sample group policy in Step 2 and so this request will fail and return `NOT_SUBMITTED` as the registration service will not be able to find the MGM.

(disclaimer - tested on Linux, though should work for MacOS and WSL)

## Prequisites

* `docker compose` (or `docker-compose`)
* `curl`
* optionally, `jq`

## Start up

Build and publish the OSGi images:

```shell
./gradlew publishOSGi -PbaseImage=docker-remotes.software.r3.com/azul/zulu-openjdk
```

You may need to log into R3's artifcatory docker instance using your API token.  

```shell
docker login docker-remotes.software.r3.com -p MY-API-TOKEN -u firstname.secondname@r3.com
```

Then

```shell
cd applications/workers/release/deploy
docker-compose up --remove-orphans 
```

## Upload a CPI

### Build a cpb

Build the `helloworld` cpb:

```shell
./gradlew testing:cpbs:helloworld:cpb
```

which gets built here:

```shell
./testing/cpbs/helloworld/build/libs/corda-helloworld-cpb-5.0.0.0-SNAPSHOT-package.cpb
```

This `cpb` (at the time of writing) only contains _one_ `cpk`.  We generally recommend using a `cpb` (or `cpi`) that contains _two or more_ `cpk` files.  The `testing/cpbs/crypto-custom-digest-two-consumer` (again, at the time of writing) contains _two_ cpks, and is perhaps a better candidate to use.

### Manually create a CPI

The suffix is irrelevant.  We just need a group policy file inside the archive for it to be a CPI.

Create a group policy file (filename _is important and case sensitive_), `GroupPolicy.json`:

```json
{  "groupId": "placeholder" }
```

Open your `cpb` in your archive tool of choice, and copy `GroupPolicy.json` into it.

If on the Mac or Linux, you can just now just set a variable pointing at the cpb:

```shell
CPB=$(find . -type f -name "*helloworld*.cpb")
```

For bash users:

```shell
echo '{ "groupId": "placeholder" }' >| ~/GroupPolicy.json
zip $CPB  -j ~/GroupPolicy.json 
```

### Uploading a CPI

Again, at the time of writing, the file suffix doesn't matter, just that the file contains a group policy file.

```shell
# curl --insecure -u admin:admin  -s -F upload=@testing/cpbs/helloworld/build/libs/corda-helloworld-cpb-5.0.0.0-SNAPSHOT-package.cpb https://localhost:8888/api/v1/cpi/   | jq -r '.["id"]'

curl --insecure -u admin:admin  -s -F upload=@$CPB https://localhost:8888/api/v1/cpi/
# { "id" : "6eb3bec9-791e-4695-80e1-cdb5337e0db9" }
```

Or capture it in a local variable:

```shell
REQUEST_ID=$(curl --insecure -u admin:admin  -s -F upload=@$CPB https://localhost:8888/api/v1/cpi/   | jq -r '.["id"]')
```

vNext:

```shell
read REQUEST_ID CPI_HASH < <(echo $(curl --insecure -u admin:admin  -s -F upload=@$CONNECT4 https://localhost:8888/api/v1/cpi/ | jq -r '.id, .cpiFileChecksum'))
```


### Checking the status of the CPI

Use the `cpi/status/:requestId` end point:

```shell
# curl --insecure -u admin:admin  https://localhost:8888/api/v1/cpi/status/6eb3bec9-791e-4695-80e1-cdb5337e0db9

curl --insecure -u admin:admin  https://localhost:8888/api/v1/cpi/status/$REQUEST_ID
# {"status":"OK"}
```

## Create Virtual Node

vNext:

```shell
X500="CN=Testing, OU=Application, O=R3, L=London, C=GB"

HOLDING_ID=$(curl --insecure -u admin:admin -d '{ "request": { "cpiIdHash": "'"$CPI_HASH"'", "x500Name": "'"$X500"'"  } }' https://localhost:8888/api/v1/virtualnode/create | jq -r '.holdingIdHash')

# {"x500Name":"CN=Testing, OU=Application, O=R3, L=London, C=GB","cpiId":{"cpiName":"dummy_name","cpiVersion":"dummy_version","signerSummaryHash":"{\"algorithm\": \"SHA-256\", \"serverHash\": \"\\u0000\\u0000\\u0000\\u0000\\u0000\\u0000\\u0000\\u0000\"}"},"cpiIdHash":"dummy_cpi_id_short_hash","mgmGroupId":"dummy_mgm_group_id","holdingIdHash":"8F8A2A3EB0D6","vaultDdlConnectionId":"fcdbee83-fa51-4281-aaaa-1331b0f3a0ca","vaultDmlConnectionId":"150a17b4-1368-4eb2-9b24-42526c9176cd","cryptoDdlConnectionId":"b4b1f94e-704c-448a-9943-f6baae71c8ae","cryptoDmlConnectionId":"b72c9c42-937d-49fc-8d27-676496ca8071"}
```

NB.  quote-soup due to `bash` treating everything as text inside single quotes.

## Execute flow

```shell
curl --insecure -u admin:admin -d '{ "requestBody": "{ \"opponentX500Name\":\"any value\", \"startingSlotPlayed\":\"1\"}" }' https://localhost:8888/api/v1/flow/start/$HOLDING_ID/r1/net.corda.demo.connectfour.StartConnectFourGameFlow

# {"isExistingFlow":false,"flowStatus":{"holdingShortId":"ED1A79C5EFE6","clientRequestId":"r1","flowId":null,"flowStatus":"START_REQUESTED","flowResult":null,"flowError":null,"timestamp":"2022-03-09T13:17:12.415003Z"}}
```

### Check flow status

```shell
curl --insecure -u admin:admin https://localhost:8888/api/v1/flow/status/$HOLDING_ID/r1
```

## Tear down

Stop the cluster using `CTRL+C` and

```shell
docker-compose down
```

## Complete bash script

We assume each step just works:

```shell
#  Find CPB - assumes you've built it
CONNECT4=$(find $(pwd) -type f -name "*connect*cpb")

# add GroupPolicy.json to ^^^ to make this a "CPI"
echo '{ "groupId": "placeholder" }' >| ~/GroupPolicy.json
zip $CONNECT4  -j ~/GroupPolicy.json 

#  Upload CPI
read REQUEST_ID CPI_HASH < <(echo $(curl --insecure -u admin:admin  -s -F upload=@$CONNECT4 https://localhost:8888/api/v1/cpi/ | jq -r '.id, .cpiFileChecksum'))

#  Check status
sleep 5
curl --insecure -u admin:admin  https://localhost:8888/api/v1/cpi/status/$REQUEST_ID

#  Create virtual node
X500="CN=Testing, OU=Application, O=R3, L=London, C=GB"

HOLDING_ID=$(curl --insecure -u admin:admin -d '{ "request": { "cpiFileChecksum": "'"$CPI_HASH"'", "x500Name": "'"$X500"'"  } }' https://localhost:8888/api/v1/virtualnode/create | jq -r '.holdingIdHash')

# Start a flow
curl --insecure -u admin:admin -d '{ "requestBody": "{ \"opponentX500Name\":\"any value\", \"startingSlotPlayed\":\"1\"}" }' https://localhost:8888/api/v1/flow/start/$HOLDING_ID/r1/net.corda.demo.connectfour.StartConnectFourGameFlow
# {"isExistingFlow":false,"flowStatus":{"holdingShortId":"ED1A79C5EFE6","clientRequestId":"r1","flowId":null,"flowStatus":"START_REQUESTED","flowResult":null,"flowError":null,"timestamp":"2022-03-09T13:17:12.415003Z"}}

# Check status
curl --insecure -u admin:admin https://localhost:8888/api/v1/flow/status/$HOLDING_ID/r1

```

## Debugging

The following describes how to debug into the flow worker locally.  Alternatively you can connect a "Remote JVM Debug" instance to the port specified in the `docker-compose.yaml`.

Firstly, go to the "services" in Intellij, and stop the flow worker container.

![debug-worker-stop-container](https://user-images.githubusercontent.com/1275154/157671388-a645a5c9-1992-4f1d-b5f4-c26bbe1ededb.png)

Next, create a "JAR Application configuration":

![debug-worker-process](https://user-images.githubusercontent.com/1275154/157671362-acc7eedf-b97a-4e5b-995a-de7705935ba9.png)

1.  Set the location to the `jar`
2.  (optional - set the debug port to match the value in the `docker-compose.yaml` file)
3.  Set the command line arguments to:
```
--instanceId=1 --messagingParams kafka.common.bootstrap.servers=localhost:9093 
```
and we set the Kafka server location to the port _exposed by Docker_.

4.  The `instanceId` matches what is in the `docker-compose.yaml`
5.  Ensure that we always build the `flow-worker` via its `gradle` task before we run the `jar` to ensure it is up to date.

Since the Docker compose container flow worker process is stopped you can now start this configuration (use the Debug button, obviously).

You should now be able to debug into the flow-worker **and any CPI that you are testing**.

Note that if both the container and this JAR Application configuration are running with the same `instanceId` you may encounter "problems".


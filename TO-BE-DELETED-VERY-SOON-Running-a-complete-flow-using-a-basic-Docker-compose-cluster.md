** SEE [Running A Complete Flow](https://github.com/corda/corda-runtime-os/wiki/Running-A-Complete-Flow) for non-docker bits people want (as in me (Chris Barratt), I want to keep those bits for now.)**

**NOTE:  Superceded by using [Local dev with Kubernetes](https://r3-cev.atlassian.net/wiki/spaces/CB/pages/3912957998/Local+Development+with+Kubernetes) to provide the Corda cluster**

Instructions left here for how:

* build `docker` images locally (and using our Artifactory instance)
* to run a flow using `curl` and the command line.

## Prequisites

* Linux/MacOS/WSL:
  * `docker compose` (or `docker-compose`), `curl`, `jq`
* Windows (and Linux/MacOS)
   * Powershell 7.x

## Known Issues

(to be fixed)

* Allow some time for the `cpk` to arrive and be unpacked in the `flow-worker` after an upload
* Only the first `cpi` uploaded is accepted, of two or more `cpis` that only differ by `GroupPolicy.json`.  Subsequent uploads seem to 'succeed' but haven't.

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

Build the `calculator` cpb:

```shell
./gradlew testing:cpbs:calculator:cpb
```

which gets built here:

```shell
./testing/cpbs/calculator/build/libs/calculator-5.0.0.0-SNAPSHOT-package.cpb
```

This `cpb` (at the time of writing) only contains _one_ `cpk`.  We generally recommend using a `cpb` (or `cpi`) that contains _two or more_ `cpk` files.  The `testing/cpbs/crypto-custom-digest-two-consumer` (again, at the time of writing) contains _two_ cpks, and is perhaps a better candidate to use for testing other aspects of Corda5.

### Manually create a CPI

The suffix is irrelevant.  We just need a group policy file inside the archive for it to be a CPI.

Create a group policy file (filename _is important and case sensitive_), `GroupPolicy.json`:

```json
{  "groupId": "placeholder" }
```

Open your `cpb` in your archive tool of choice, and copy `GroupPolicy.json` into it.

If on the Mac or Linux, you can just now just set a variable pointing at the cpb:

```shell
CPB=$(find . -type f -name "*calculator*.cpb")
```

For bash users:

```shell
echo '{ "groupId": "placeholder" }' >| ~/GroupPolicy.json
zip $CPB  -j ~/GroupPolicy.json 
```

### Uploading a CPI

Again, at the time of writing, the file suffix doesn't matter, just that the file contains a group policy file.

```shell
curl --insecure -u admin:admin  -s -F upload=@$CPB https://localhost:8888/api/v1/cpi/
```

Or capture them in local variables:

```shell
read REQUEST_ID < <(echo $(curl --insecure -u admin:admin  -s -F upload=@$CPB https://localhost:8888/api/v1/cpi/ | jq -r '.id'))
```

You need `REQUEST_ID` to determine the status (next), which returns the `CPI_HASH` and allows you to create a _Virtual Node_.

### Checking the status of the CPI and get the CPI Hash

Use the `cpi/status/:requestId` end point:

```shell
# curl --insecure -u admin:admin  https://localhost:8888/api/v1/cpi/status/6eb3bec9-791e-4695-80e1-cdb5337e0db9

curl --insecure -u admin:admin  https://localhost:8888/api/v1/cpi/status/$REQUEST_ID
```

## Create Virtual Node
**NB:** Pick one of 2 following methods. Attempting to create the virual node a second time results in an error that will not contain the holding ID hash that is needed.

Given some `X500` name and a `CPI_HASH` (of a successful upload) we can create a _virtual node_:

```shell
curl --insecure -u admin:admin -d '{ "request": { "cpiFileChecksum": "0123456789ab", "x500Name": "CN=Testing, OU=Application, O=R3, L=London, C=GB"  } }' https://localhost:8888/api/v1/virtualnode
```

Or using variable capture from above:

```shell
X500="CN=Testing, OU=Application, O=R3, L=London, C=GB"

# Capture the HOLDING_ID
HOLDING_ID=$(curl --insecure -u admin:admin -s -d '{ "request": { "cpiFileChecksum": "'"$CPI_HASH"'", "x500Name": "'"$X500"'"  } }' https://localhost:8888/api/v1/virtualnode | jq -r '.holdingIdHash')
```

NB.  quote-soup due to `bash` treating everything as text inside single quotes.

## Execute flow

```shell
curl --insecure -u admin:admin -X PUT -d '{ "requestBody": "{ \"a\":10, \"b\":20 }" }' https://localhost:8888/api/v1/flow/$HOLDING_ID/r1/net.corda.testing.calculator.CalculatorFlow
```

### Check flow status

```shell
curl --insecure -u admin:admin https://localhost:8888/api/v1/flow/$HOLDING_ID/r1
```

## Tear down

Stop the cluster using `CTRL+C` and

```shell
docker-compose down
```

## Scripts for testing

### Bash script

We assume each step just works:

```shell
#  Find CPB - assumes you've built it
CPB=$(find $(pwd) -type f -name "*flow-worker-dev*cpb")

# add GroupPolicy.json to ^^^ to make this a "CPI"
echo '{ "groupId": "placeholder" }' >| ~/GroupPolicy.json
zip $CPB -j ~/GroupPolicy.json

#  Upload CPI
read REQUEST_ID < <(echo $(curl --insecure -u admin:admin  -s -F upload=@$CPB https://localhost:8888/api/v1/cpi/ | jq -r '.id'))
printf "\nRequest id = $REQUEST_ID  \n\n"

#  Check status
sleep 1
read STATUS CPI_HASH < <(echo $(curl --insecure -u admin:admin -s https://localhost:8888/api/v1/cpi/status/$REQUEST_ID | jq -r '.status, .checksum'))
printf "\nRequest id = $REQUEST_ID   CPI hash = $CPI_HASH   Status = $STATUS\n\n"

#  Create virtual node
X500_BOB="CN=Bob, OU=Application, O=R3, L=London, C=GB"

HOLDING_ID_BOB=$(curl --insecure -u admin:admin -s -d '{ "request": { "cpiFileChecksum": "'"$CPI_HASH"'", "x500Name": "'"$X500_BOB"'"  } }' https://localhost:8888/api/v1/virtualnode | jq -r '.holdingIdHash')
printf "\nHolding id = $HOLDING_ID_BOB\n\n"


#  WARNING - wait here for a bit for the cpk to arrive in the flow worker
sleep 5


# Start a flow
curl --insecure -u admin:admin -d '{ "requestBody": "{ \"a\":10, \"b\":20 }" }' https://localhost:8888/api/v1/flow/$HOLDING_ID_BOB/r1/net.corda.testing.calculator.CalculatorFlow


# Check status
sleep 2
curl --insecure -u admin:admin https://localhost:8888/api/v1/flow/status/$HOLDING_ID_BOB/r1


## BONUS:  SECOND VNODE
X500_ALICE="CN=Alice, OU=Application, O=R3, L=London, C=GB"
HOLDING_ID_ALICE=$(curl --insecure -u admin:admin -s -d '{ "request": { "cpiFileChecksum": "'"$CPI_HASH"'", "x500Name": "'"$X500_ALICE"'"  } }' https://localhost:8888/api/v1/virtualnode | jq -r '.holdingIdHash')
printf "\nHolding id = $HOLDING_ID_ALICE\n\n"


curl --insecure -u admin:admin -X PUT -d '{ "requestBody": "{ \"a\":30, \"b\":40 }" }' https://localhost:8888/api/v1/flow/start/$HOLDING_ID_ALICE/r1/net.corda.testing.calculator.CalculatorFlow

sleep 2
curl --insecure -u admin:admin https://localhost:8888/api/v1/flow/$HOLDING_ID_ALICE/r1

```


### Powershell 7.x

Works on Windows, and even Linux/MacOS

```powershell

# Add Group Policy file to CPB to make it a CPI
$CPB=(gci -Path . -Recurse | where {$_.Name -like 'flow-worker-dev*cpb'}).FullName

echo '{"groupId":"placeholder"}' > ~/GroupPolicy.json
Compress-Archive -update ~/GroupPolicy.json $CPB

# Upload the CPB
$JSON = curl --insecure -u admin:admin  -s -F upload=@$CPB https://localhost:8888/api/v1/cpi/
$REQUEST_ID =(echo $JSON | ConvertFrom-Json).id

echo "Request id = $REQUEST_ID"

# Check upload status
sleep 2
$JSON = curl --insecure -u admin:admin  https://localhost:8888/api/v1/cpi/status/$REQUEST_ID
$CPI_HASH =(echo $JSON | ConvertFrom-Json).cpiFileChecksum
echo "Request id = $REQUEST_ID   CPI Hash = $CPI_HASH"

# Create Virtual Node
$X500_BOB="CN=Bob, OU=Application, O=R3, L=London, C=GB"
$PAYLOAD=@{ request = @{ cpiFileChecksum = "$CPI_HASH"; x500Name = "$X500_BOB" } }
$JSON = $PAYLOAD | ConvertTo-Json | curl --insecure -u admin:admin -s -d '@-' https://localhost:8888/api/v1/virtualnode
$HOLDING_ID_BOB =(echo $JSON | ConvertFrom-Json).holdingIdHash
echo "Holding id = $HOLDING_ID_BOB"

#  WARNING - wait here for a bit for the cpk to arrive in the flow-worker
sleep 5

# Start Flow
$PAYLOAD=@{ requestBody= "`{ `"a`":10, `"b`":20 `}" }
$JSON = $PAYLOAD | ConvertTo-Json | curl --insecure -u admin:admin -s -X PUT -d '@-' https://localhost:8888/api/v1/flow/$HOLDING_ID_BOB/r1/net.corda.testing.calculator.CalculatorFlow
echo $JSON
echo ""
sleep 1

# Check flow status
curl --insecure -u admin:admin https://localhost:8888/api/v1/flow/$HOLDING_ID_BOB/r1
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


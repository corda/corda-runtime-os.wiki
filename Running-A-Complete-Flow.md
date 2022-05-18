Currently (2022-05-18) we only support running cordapp 'flows'. To run a flow you have create a CPI for the Cordapp.  This is signed CPB with a GroupPolicy added. You have to upload the CPI to the cluster and create a virtual node in the cluster to run the Cordapp within the CPI.  Then you will be able to trigger flow execution for your Cordapp flow followed by collecting results from completed flow executions.  
 
## Prequisites

* Linux/MacOS/WSL:
  * `curl`, `jq`
* Windows (and Linux/MacOS)
   * Powershell 7.x
* a running Corda cluster. ([We have instructions for bringing up a corda cluster running locally on kubernetes.](https://github.com/corda/corda-runtime-os/wiki/Local-development-with-Kubernetes))
* corda-cli, [tool that implements various utilities for managing corda](https://github.com/corda/corda-cli-plugin-host/tree/release/version-1.0.0/plugins/package).

## Known Issues

(to be fixed)

* Allow some time for the `cpi` to arrive and be unpacked in the `flow-worker` after an upload
* Only the first `cpi` uploaded is accepted, of two or more `cpis` that only differ by `GroupPolicy.json`.  Subsequent uploads seem to 'succeed' but haven't.

## Corda-cli


## Create a CPI from a Cordapp 



CorDapps are built as CPB files. To use the CorDapp we need to create a CPI from CPB file.  A CPI file is a signed CPB file containing a group policy. [You need to use corda-cli to do this.](https://github.com/corda/corda-cli-plugin-host/tree/release/version-1.0.0/plugins/package).


### Uploading a CPI

Again, at the time of writing, the file suffix doesn't matter, just that the file contains a group policy file.

```CPI=<CPI-file-path>```

```shell
curl --insecure -u admin:admin  -s -F upload=@$CPI https://localhost:8888/api/v1/cpi/
```

Or capture them in local variables:

```shell
read REQUEST_ID < <(echo $(curl --insecure -u admin:admin  -s -F upload=@$CPI https://localhost:8888/api/v1/cpi/ | jq -r '.id'))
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
## Scripts for testing

### Bash script

We assume each step just works:

```shell
#  Find CPI - assumes you've built it
CPI=$(find $(pwd) -type f -name "*flow-worker-dev*cpb")

# add GroupPolicy.json to ^^^ to make this a "CPI"
echo '{ "groupId": "placeholder" }' >| ~/GroupPolicy.json
zip $CPI -j ~/GroupPolicy.json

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

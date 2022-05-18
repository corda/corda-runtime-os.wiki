Currently (2022-05-18) we only support running Cordapp 'flows'. 

To run a CorDapp flow:
1. create a CPI file from the CPB file that gets built for the Cordapp
2. upload the CPI to the corda cluster
3. create virtual node in corda cluster to run the CorDapp

Then you can start flows and collect results from completed flows.
 
## Prequisites

* Linux/MacOS/WSL:
  * `curl`, `jq`
* Windows (and Linux/MacOS)
   * Powershell 7.x
* a running Corda cluster. ([We have instructions for bringing up a corda cluster running locally on kubernetes.](https://github.com/corda/corda-runtime-os/wiki/Local-development-with-Kubernetes))
* corda-cli, [a tool that implements various utilities for managing Corda and CorDapps](https://github.com/corda/corda-cli-plugin-host/tree/release/version-1.0.0/plugins/package).

## Known Issues

(to be fixed)

* Allow some time for the `CPI` to arrive and be unpacked in the `flow-worker` after an upload
* Only the first `CPI` uploaded is accepted, of two or more `CPIs` that only differ by `GroupPolicy.json`.  Subsequent uploads seem to 'succeed' but haven't.

## Create a CPI from a Cordapp 

[To create CPI follow the instructions as provided by the corda/corda-cli-plugin-host repository.](https://github.com/corda/corda-cli-plugin-host/tree/release/version-1.0.0/plugins/package).

### Uploading a CPI

The following instructions assume you using bash.  Towards the end 2 scripts are given that echo these steps again in bash but also in PowerShell v7

Set the CPI environment variable to our CPI file location:

```CPI=<path-to-CPI-file>```

```shell
curl --insecure -u admin:admin  -s -F upload=@$CPI https://localhost:8888/api/v1/cpi/
```

Again, but this capturing the REQUEST_ID from the JSON reponse from the cluster.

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
### Change this line though!

$CPI=<path-to-CPI-file>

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

### Change this line!
$CPI=<path-to-CPI-file>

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

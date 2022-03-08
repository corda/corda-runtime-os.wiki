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

Create a group policy file (filename _is important and case sensitive_), `GroupPolicy.json`:

```json
{  "groupId": "placeholder" }
```

Open your `cpb` in your archive tool of choice, and copy `GroupPolicy.json` into it.

If on the Mac or Linux, you can just now just set a variable pointing at the cpb:

```shell
CPB=$(find . -type f -name "*helloworld*.cpb")
```

### Uploading a CPI

Again, at the time of writing, the file suffix doesn't matter, just that the file contains a group policy file.

```shell
# curl --insecure -u admin:admin  -s -F upload=@testing/cpbs/helloworld/build/libs/corda-helloworld-cpb-5.0.0.0-SNAPSHOT-package.cpb https://localhost:8888/api/v1/cpi/   | jq -r '.["id"]'

curl --insecure -u admin:admin  -s -F upload=@$CPB https://localhost:8888/api/v1/cpi/   | jq -r '.["id"]'
# 6eb3bec9-791e-4695-80e1-cdb5337e0db9
```

Or capture it in a local variable:

```shell
REQUEST_ID=$(curl --insecure -u admin:admin  -s -F upload=@$CPB https://localhost:8888/api/v1/cpi/   | jq -r '.["id"]')
```

### Checking the status of the CPI

Use the `cpi/status/:requestId` end point:

```shell
# curl --insecure -u admin:admin  https://localhost:8888/api/v1/cpi/status/6eb3bec9-791e-4695-80e1-cdb5337e0db9

curl --insecure -u admin:admin  https://localhost:8888/api/v1/cpi/status/$REQUEST_ID
# {"status":"OK"}
```

## Create Virtual Node

TODO

## Execute flow

TODO

## Tear down

Stop the cluster using `CTRL+C` and

```shell
docker-compose down
```

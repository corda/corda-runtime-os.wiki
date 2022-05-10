# Corda 5 - Digital Ledger Technology
Corda 5 is the next generation of [R3's](http://www.r3.com) [digital ledger technology](https://www.corda.net/). 

We currently (as of 2022-04-26) do not ship or make publicly available all the the object code (jar files, class files, etc).  So those looking to write an application, known as a CorDapp, using Corda 5 will have to download and build from source as those who would want to inspect and audit the source.

# Corda 5 Repositories
The code implementing Corda 5 and to the building and deployment processes of a Corda 5 cluster is split across these repositories: 
* corda/corda-runtime-os
* corda/corda-api
* corda/corda-cli-plugin-host
* corda/corda-dev-helm (required for deployment)

## Automated checkout script - optional 
The following script is provided for convenience but you may also manually check out the projects if desired.
```
#!/bin/bash

mkdir corda
cd ./corda
git clone https://github.com/corda/corda-runtime-os.git 
git clone https://github.com/corda/corda-api.git 
git clone https://github.com/corda/corda-cli-plugin-host.git 
git clone https://github.com/corda/corda-dev-helm.git # Required for deployment
```

**NB:** In order to build the code successfully all the cloned repositories should immediate children of the same parent directory. 
For Corda 5 we have adopted [Gradle's composite build](https://docs.gradle.org/current/userguide/composite_builds.html) in order to simplify the overall building process for the end user. The composite build is a centralized build process where a Gradle task is triggered from one project and includes the other required builds (known as included builds).

See following sections for more details.

# Requirements

## Hardware 
Most of the computers that we use to develop, build and test Corda 5 have:
* Gen 9 Intel (6 cores / 12 threads) CPUs
* 32GiB RAM
* At least 30GiB disk.

This is **not** a minimal specification. This what is known to work with the code as of 2022-04-26 and that is still under developement. 

## Software
## Operating Systems

Corda 5 should run on and be developed on:
* MacOS
* Linux
* Windows 10/11

## Other Software
* [Java (Azul Zulu JDK 11)](https://www.azul.com/downloads/?version=java-11-lts&package=jdk) (NB other versions should work but have not been extensively tested yet)
* [Intellij ~v2021.X.Y community edition](https://www.jetbrains.com/idea/)
* git ~v2.24.1
* docker-engine ~v20.X.Y or docker-desktop ~v3.5.X 
* Kubernetes (incl. kubectl)
* [Helm](https://helm.sh/docs/intro/install/)

## Building Corda 5
To build clone each repository in the same parent directory: 
 * corda/corda-runtime-os
 * corda/corda-api
 * corda/corda-cli-plugin-host

As the projects have been configured to use composite build you only need to run a single build task from the corda-runtime-os project.
The composite build is evaluated based off boolean property 'CompositeBuild' (this will need to be updated to true as it is set to false by default) in the gradle.properties in the root directory of the corda-runtime-os project and based on the project/folder naming (as above). If for some reason the projects are named differently the project name references can be updated in the same gradle.propetties file. See below:

```
# Enables the substitution of binaries for source code if it exists in expected location
# Default behaviour is false.
compositeBuild=false
cordaApiLocation=../corda-api
cordaPluginsLocation=../corda-internal-gradle-plugins
cordaCliHostLocation=../corda-cli-plugin-host
```

From the <parent-dir>/corda-runtime-os directory run the following command:

```./gradlew publishOSGiImage```

## Deploying a Local Corda 5 Cluster
[Follow these instructions](https://github.com/corda/corda-runtime-os/wiki/Local-development-with-Kubernetes)

## Testing
There is set of end-to-end tests that can be run with a working cluster as setup following the instructions referenced above.
Change directory <parent-dir>/corda-runtime-os, then run the following command:

```./gradlew :applications:workers:release:rpc-worker:e2eTest```
 





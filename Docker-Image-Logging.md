# Building Specific Docker Image

Building a specific docker image can be done with ...

`./gradlew :applications:workers:release:db-worker:publishOSGiImage`

# Running Specific Docker Image

Running a specific docker image, which defaults to logging to the console, can be done with ...

`docker run corda-os-docker-dev.software.r3.com/corda-os-db-worker:latest-local`

Instead, to log to `/logs/app.log`, specify the alternate LOG4J Config File using `LOG4J_CONFIG_FILE` ...

`docker run -e LOG4J_CONFIG_FILE=log4j2.xml corda-os-docker-dev.software.r3.com/corda-os-db-worker:latest-local`

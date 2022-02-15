# Debugging Integration Tests With Postgres

Firstly, locate the `integrationTest` that you intend to run in Intellij, and run it to create the run/debug configuration.

In a console, run the Docker postgres image:

```shell
docker run --rm --name test-instance -e POSTGRES_PASSWORD=password -p 5432:5432 postgres
```

then in your Intellij run/debug configuration add `-PpostgresPort=5432`  (note:  **not** `-D`):

![integration-test-postgres](https://user-images.githubusercontent.com/1275154/154064168-30e567ea-dd1e-49cb-ba7e-2c40164b3344.png)


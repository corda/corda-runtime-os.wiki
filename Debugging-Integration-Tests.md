# Debugging Integration Tests

To run a set of integration tests (and others), locate and run both 
the `clean` and `integrationTest` tasks:

![gradle](./images/debugging-gradle.png)

Then edit the `integrationTest` configuration to run the `clean` task before launch,
and append `-D-runjdb=5005`:

![config1](./images/debugging-config1.png)

Next, create a "Remote JVM Debug" configuration, ensuring the port matches the one used
previously, i.e. `5005`

![jvmdbg](./images/debugging-config2.png)

Run the `integrationTest` task, once it starts, it will pause and wait.

Finally, run the `Remote JVM Debug` task to connect, and you can debug into the
integration test.


```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```
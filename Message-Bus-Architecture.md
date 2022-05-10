
The message bus architecture is primarily designed to allow for separation of the logic of the message _patterns_ (ie. subscriptions/publishers) from the underlying technology that delivers the messages themselves (either Kafka or a database).

There's a nice diagram of the [architecture on the design repo](https://github.com/corda/platform-eng-design/blob/master/core/corda-5/corda-5.1/flow-worker/messaging/CORDA-2899-message-pattern-structure.md).

## Using the different message buses

Each bus is designed to be bundled into an application separately.  You will need to specify in your build _which_ bus you wish to use.

The following are the steps that _should_ work for each message bus.

### Using the Kafka message bus

For the Kafka message bus you'll need at least this in your `build.gradle`:

```groovy
    implementation project(":components:kafka-topic-admin")

    runtimeOnly project(":libs:messaging:kafka-topic-admin-impl")
    runtimeOnly project(":libs:messaging:kafka-message-bus-impl")
```

### Using the DB message bus

Unfortunately there's a lot of boiler plate in getting the db message bus working.  It's basically just getting the correct dependencies included in your `build.gradle`.

Here are the things you need to add to your `build.gradle` for the DB message bus:

```groovy
    runtimeOnly project(":libs:messaging:messaging-impl")
    runtimeOnly project(":libs:messaging:db-message-bus-impl")
    runtimeOnly project(":libs:schema-registry:schema-registry-impl")

    runtimeOnly "org.apache.aries.spifly:org.apache.aries.spifly.dynamic.bundle:$ariesDynamicBundleVersion"
    runtimeOnly "com.sun.activation:javax.activation:$activationVersion"
    runtimeOnly "org.hsqldb:hsqldb:$hsqldbVersion"
    runtimeOnly "org.postgresql:postgresql:$postgresDriverVersion"
```

### "In-memory" testing using the `db-message-bus`

When testing libraries and components it's likely that you'll want to forego Kafka for messaging and, instead, opt for an in-memory message bus.  For this we have decided to use the DB message bus, using the HSQL in-memory database.

This will be very similar to the changes needed for using the `db-message-bus` for actual database messaging.  The main difference is that you'll need to add some dependencies and adjust your test and `test.bndrun` file as well.

Here are the things you need to add to your `build.gradle` for testing on the DB message bus:

```groovy
    integrationTestImplementation project(":testing:db-message-bus-testkit")

    integrationTestRuntimeOnly project(":libs:messaging:messaging-impl")
    integrationTestRuntimeOnly project(":libs:messaging:db-message-bus-impl")
    integrationTestRuntimeOnly project(":libs:schema-registry:schema-registry-impl")

    integrationTestRuntimeOnly "org.apache.aries.spifly:org.apache.aries.spifly.dynamic.bundle:$ariesDynamicBundleVersion"
    integrationTestRuntimeOnly "com.sun.activation:javax.activation:$activationVersion"
    integrationTestRuntimeOnly "org.hsqldb:hsqldb:$hsqldbVersion"
```

Here are the things you need to add to your `test.bndrun` for testing on the DB message bus:

```
    bnd.identity;id='net.corda.messaging-impl',\
    bnd.identity;id='net.corda.db-message-bus-impl',\
    bnd.identity;id='net.corda.db-orm-impl',\
    bnd.identity;id='net.corda.schema-registry-impl',\
    bnd.identity;id='net.bytebuddy.byte-buddy',\
    bnd.identity;id='org.hsqldb.hsqldb',\
```

And, finally, you'll need to add `DBSetup::class` to your OSGi test class as a `@ServiceExtension`:

```kotlin
 @ExtendWith(ServiceExtension::class, DBSetup::class)
class SomeOSGiIntegrationTest {
```

This will allow the in-memory database to be correctly set up with the necessary tables for messaging (note, this automatic database setup only works for HSQL - PostgreSql is not supported).
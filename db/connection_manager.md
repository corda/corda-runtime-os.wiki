# Corda Databases and the DbConnectionManager<!-- omit in TOC -->

- [The Corda Cluster DB](#the-corda-cluster-db)
- [The DB Connection Manager](#the-db-connection-manager)
  - [Getting an EntityManagerFactory for a _static_ DB](#getting-an-entitymanagerfactory-for-a-static-db)
  - [Getting an EntityManagerFactory for a _dynamic_ DB](#getting-an-entitymanagerfactory-for-a-dynamic-db)
  - [Saving connection details](#saving-connection-details)

Corda 5 uses a number of databases as per diagram below.
This document describes how to interact with these databases from within Corda.

![DBs](./images/corda_db.png)

Databases in the diagram could be different physical DBs and/or DB hosts, or the could be logically parts in the "main" DB, separated by schemas, for example. Corda however always treats them as separate DBs that have their own DB configuration.

There are 2 types of databases:

- _static_: cluster db, rbac db, cluster crypto db: these are a fixed set of DBs created as part of installing the corda cluster and do not change at runtime.
- _dynamic_: vnode vault and vnode crypto DBs: these are specific to a virtual node hosted on the cluster so new ones can be added to the cluster at runtime as new VNodes are being onboarded.

## The Corda Cluster DB

The corda cluster DB is the _main_ DB, managing configuration for the cluster itself. Credentials needed to access this DB are always passed in as start-up parameters to the workers & processors (DB Processor and Crypto Processor).
One of the tables in this database is the `db_connection` table, which contains DB configuration for the other databases in the cluster.

Connections are identified by their `name` (e.g `corda-rbac`), and `privilege` (`DDL` or `DML`.

## The DB Connection Manager

The `DbConnectionManager` is a singleton component that provides an interface to fetch `EntityManagerFactory` objects for a given DB.
It must be initialised with the cluser db configuration so it can fetch other DB configuration from the cluster DB. This means this component has to be bootstrapped early on in the Processor lifecycle and any components that are dependent on a DB connection need to wait to start until this initialisation is complete.

The `DbConnectionManager` provides 2 methods to fetch an `EntityManagerFactory` as well as a method to be able to save a new DB configuration.

### Getting an EntityManagerFactory for a _static_ DB

`EntityManagerFactory` for _static_ DBs can fetched using the following function of the `DbConnectionManager`:

```kotlin
fun getOrCreateEntityManagerFactory(db: CordaDb, privilege: DbPrivilege): EntityManagerFactory
```

In order to create an `EntityManagerFactory` we must know the JPA annotated entities that `EntityManager`s created from this factory will manage. For this we have a `JpaEntitiesRegistry` that allows us to specify the classes that are related to a given `CordaDb`. 
This is usually done in the DB Processor.
For example:

```kotlin
entitiesRegistry.register(CordaDb.RBAC.persistenceUnitName, RbacEntities.classes)
```

### Getting an EntityManagerFactory for a _dynamic_ DB

`EntityManagerFactory` for _dynamic_ DBs can fetched using the following function of the `DbConnectionManager`:

```kotlin
fun getOrCreateEntityManagerFactory(name: String, privilege: DbPrivilege, entitiesSet: JpaEntitiesSet):
            EntityManagerFactory
```

In this case, the name must be specified as a string (e.g. `vnode_vault_<holding-id-hash>`) and this name will be stored in the VNode configration table.
This method also needs an `JpaEntitiesSet`. This could be a one fetched from the `JpaEntitiesRegistry` for schemas that are _"well known"_ (e.g. VNode Crypto DB), or it could be dynamic in case of VNode custom schemas. Note that for the latter the classes need to be in the correct classloader, which may be the DB Sandbox. Details for this need to be confirmed.

### Saving connection details

In case of VNodes, we need to save new DB connection details at runtime using the following function:

```kotlin
fun putConnection(
        name: String,
        privilege: DbPrivilege,
        config: SmartConfig,
        description: String?,
        updateActor: String)
```

DB connection details can either be provided as part of the VNode onboarding, in which case the DB is "managed" outside of Corda, or Corda can create a new "logical" DB inside the cluster DB using an implementation of `DbAdmin`.
Currently there is only a _Postgres_ implementation, in the future other RMDBs will be added, or other implementations could interface with external managed services for provisioning DBs.

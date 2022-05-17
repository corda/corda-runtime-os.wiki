# Tenant
Corda 5 is a multi-tenanted system where the tenant is defined in terms of a member or vnode. However, the Crypto Library manages keys on behalf of members as well as the cluster itself. That's why the Crypto Library uses term tenant - in case of the members (notaries, network managers, etc.) that would be their vnode id but for the cluster it's the 'cluster'.

# Assumptions and considerations
* An HSM has limited capacity. The number of keys that it can store is measured in few hundreds or in low thousands.
* Most HSM interface libraries/drivers assume that there is either  only one HSM instance per machine, like Utimaco, or per running process (like passing the location of the config files and drivers as environment variables, like AWS Cloud HSM), that require a dedicated crypto workers for such instances and involve some kind of message routing.
* Not all HSMs have the notion of partition. For those that have it, we treat partitions as separate instances of that HSM.
* Default Crypto Service (called Soft HSM) which is always present, has weaker security and uses a database to store the keys which are encrypted at rest.
* There could be several HSMs provided by a cluster host.
* As an instance of HSM can be shared between different tenants, we cannot accept key aliases directly from members due to high probability of a name clash.
* Support for the ability to store keys of different roles in different HSMs. For example, a Ledger key may be stored in an Utimaco HSM and the Session Initiating Key in Azure Key Vault. There is a notion of the HSM category which roughly corresponds to key roles.
* A tenant registers itself with each HSM category explicitly during the onboarding process.

# Overview
The library breaks its operations into two groups:
* Sensitive — implemented in a separate crypto worker, which will not run end user customisable code and is accessible only through a message bus (note that the Crypto Library will provide clients to invoke those operations so there won't be need to work with the message bus directly):
  * Key generation
  * Signing
  * HSM assignments
  * Key lookups
* Generic crypto operations — reside directly in the consuming processes:
  * Calculating digests
  * Signature verification
  * Providing metadata about public keys and digests, like algorithm

![Crypto - Simple Overview](https://user-images.githubusercontent.com/67952405/165104872-6bfb3177-4dcf-4208-82ee-d5b1c1d504cc.png)

## Layering View

![Crypto - Layering Overview](https://user-images.githubusercontent.com/67952405/165546962-123e4547-4857-4e2b-b90c-1443f3730dca.png)


The low-level crypto service implementations (the Secure Modules layer) is tenant agnostic (like most of HSM) so the the access to the keys is partitioned using the tenant id by the higher API level. 

The main idea behind layering is that the Crypto Library will provide a basis for building specialised services on the top of it, which in some case will be responsible only for correct formatting of the requests to the Crypto Library (but not limited by that as in some case those services would need to have their own persistence for example) - Accounts, Ledger Transactions, etc.

## Summary of Key Generation and Signing

The CorDapp and RPC API don't have direct access to the lower implementations as they are accessible only in the Crypto Worker.

![Crypto - Key Generation   Signing](https://user-images.githubusercontent.com/67952405/165107038-5cdcedfc-5f0a-4d15-9c21-4c7d2e2adabb.png)


## Crypto Library Public API
There are two modules in the public API:
* corda-crypto — contains basic crypto primitives available for CorDapp and services targeting CorDapps directly .
* corda-cipher-suite — contains low level definitions that are required in order to implement integrations with various HSMs or extend capabilities of the Crypto Library. These definitions _must not be made available_ for CorDapp level APIs

# Configuration




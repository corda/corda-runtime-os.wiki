- [Scope](#scope)
- [Tenant](#tenant)
- [Assumptions and Considerations](#assumptions-and-considerations)
- [Overview](#overview)
  * [Summary of Key Generation and Signing](#summary-of-key-generation-and-signing)
  * [Crypto Library Public API](#crypto-library-public-api)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Scope
To document the architecture of the crypto library.

# Tenant
The Corda 5 is multi-tenanted system where the tenant is defined in terms of a member or vnode. However the Crypto Library provides manages keys on behalf of members as well as the cluster itself. That's why the Crypto Library uses term tenant - in case of the members (notaries, network managers, etc.) that would be their vnode id but for the cluster it's the 'cluster'.

# Assumptions and Considerations
* An HSM has limited capacity, the number of keys which it's capable to store is measured in a few hundreds or in a low thousands
* Most HSM interface libraries/drivers are either assume that there is only one HSM instance per machine, like Utimaco, or per running process (like passing the location of the config files and drivers as environment variables, like AWS Cloud HSM), that will require a dedicated crypto workers for such instances and will involve some kind of message routing
* As not all HSMs have notion of partition for ones which have it we'll be treating partitions as separate instances of that HSM
* Default Crypto Service (called Soft HSM) which is always present, has weaker security and uses database to store the keys which are encrypted at rest
* There could be several HSMs provided by a cluster host
* As an instance of HSM can be shared between different tenants we cannot accept key aliases directly from members due high probability of the name clash
* To support ability to store keys of different roles in different HSMs, e.g. a Ledger key may be stored in an Utimaco HSM and the Session Initiating Key in Azure Key Vault, there will be a notion of the HSM category which roughly corresponds to key roles.
* A tenant will register itself with each HSM category explicitly during the onboarding process.

# Overview
The library will break it's operations into two groups:
* Sensitive which will be implemented in a separate crypto worker, which will not run an end user code customisable code and be accessible only through a message bus (note that the Crypto Library will provide clients to invoke those operations so there won't be need to work with the message bus directly):
  * Key generation
  * Signing
  * HSM assignments
  * Key lookups
* Generic crypto operations, which will reside directly in the consuming processes:
  * Calculating digests
  * Signature verification
  * Providing metadata about public keys and digests, like algorithm

## Communication View

![Crypto - Simple Overview](https://user-images.githubusercontent.com/67952405/165104872-6bfb3177-4dcf-4208-82ee-d5b1c1d504cc.png)

## Layering View

![Crypto - Layering Overview](https://user-images.githubusercontent.com/67952405/165518610-239620ad-ec0f-4926-a3dc-e042bfc76153.png)


## Summary of Key Generation and Signing

The low level crypto service implementations (the Secure Modules layer) is tenant agnostic (as most of HSM) so the the access to the keys is partitioned using the tenant id by the higher API level. 

The CorDapp and RPC API don't have direct access to the lower implementations as that accessible only in the Crypto Worker.

![Crypto - Key Generation   Signing](https://user-images.githubusercontent.com/67952405/165107038-5cdcedfc-5f0a-4d15-9c21-4c7d2e2adabb.png)


## Crypto Library Public API
There are two modules providing public API:
* corda-crypto - the module contains basic crypto primitives available for CorDapp and services targeting CorDapp(s) directly 
* corda-cipher-suite - the module contain low level definitions which are required in order to implement integrations with various HSMs or extend capabilities of the Crypto Library, those definitions **must not be made available** for CorDapp level APIs




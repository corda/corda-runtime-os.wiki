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

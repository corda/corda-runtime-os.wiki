# Components
## `GroupPolicyProvider`
### Description
The group policy provider supplies a `GroupPolicy.json` file to holding identities. It comes as a `GroupPolicy` Java object in a `.cpi`.

### Implementation
The `GroupPolicy` Java object implements a single class, which depends on the virtual node **read component**. 
1. The read component retrieves virtual node information for the holding identity and the **`.cpi` information component**. 
2. The `.cpi` information component retrieves the node's `.cpi` metadata, which includes the group policy files as a string. 
3. The `.cpi` information component parses the string into a `GroupPolicy` object.

`GroupPolicy` objects are cached, so multiple reads return the same object. The cache clears when the component stops or if it goes down due to down dependencies.

### Usage
The [`MembershipGroupReaderProvider`](#MembershipGroupReaderProvider) uses `GroupPolicyProvider` to expose the `GroupPolicy` object internally to any interested parties, through the group reader objects. For static networks, `GroupPolicy.json` defines the static member list. It is used in the static registration implementation of the `MemberRegistrationService`.

### Lifecycle handling
The single default implementation of the `GroupPolicy` Java object responds to incoming events with these behaviors. 

**Start event:**
* Creates cache map (if it hasn't already been created or it has been closed)
* Create registration handle for dependencies (if it hasn't already been created)

**Registration changed to status UP event:**
* Creates cache map (if it hasn't already been created or it has been closed)
* Creates callback with virtual node service so that the cache is updated when virtual node info changes.
* Sets lifecycle status to UP.

**Registration changed to status DOWN event:**
* Sets lifecycle status to DOWN.
* Closes the handle on virtual node component callback.
* Closes (nullifies) the cache map.

**Stop event:**
* Sets lifecycle status to DOWN.
* Closes the handle on virtual node component callback.
* Closes the handle on registration for dependency components.
* Closes (nullifies) the cache map.


## `MembershipGroupReaderProvider`
### Description
This component provides a group reader for a holding identity. A network member can call it to access the group data it has permission to see, such as group parameters, and to access functionality such as member lookups.

### Implementations
There is only one implementation of this component, which creates group reader instances on request and caches them for faster lookups later. It also creates subscriptions to receive group data, which it caches and uses later to create the group readers as needed. These caches are cleared when this component stops or goes down and they are recreated when the component starts or comes back up.

### Usages
Any internal component can use the `MembershipGroupReaderProvider` if it requires member lookups or a member's view of a group for group parameter. It can also be used to access the member's group policy file or `.cpi` whitelist.
For example, P2P components can use it to look up member information.

### Lifecycle handling 
The single default implementation of the `MembershipGroupReaderProvider` Java object responds to incoming events with these behaviors. 

**Start event:**
* Initiates caches for group data and group readers, if they haven't already been created.
* Creates registration handle for dependency components, if one hasn't already been created.

**Registration changed to status UP event:**
* Registers configuration change callback handler.
* Sets lifecycle status to UP.

**Registration changed to status DOWN event:**
* Sets lifecycle status to DOWN.
* Closes the handle on registered configuration callback.

**Configuration received event**
1. Sets lifecycle status to DOWN.
2. Stops subscriptions.
3. Closes caches.
4. Recreates caches.
5. Recreates subscriptions with updated configuration.
6. Sets lifecycle status to UP.

Only the MESSAGING configuration is handled. No other configurations used at the moment.

**Stop event:**
* Set lifecycle status to DOWN.
* Stop subscriptions.
* Close caches.
* Close registered callback handler for configuration and dependency services status changes.
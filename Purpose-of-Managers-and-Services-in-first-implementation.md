# Criteria for the implementation that goes in a first paper
  * Supports variables and definitions with glitch-free update propagation, causal consistency, and transactions
  * Truly distributed (not just one server, not just on one machine)
  * Supports code updates
  * Performance comparable to or better than previous algorithms with similar synchronization requirements
  * Performance better than previous algorithms that require more synchronization

# Why do we have managers? (in Julia's design)

1. A locus of control for a transaction
   * Could be the client, if we can assume the client is trusted & well-behaved
   * For performance, you want several managers so that there is no single point that all transactions have to go through
2. Eventually, not in the current design
   * Service discovery and deployment (instead of doing things at the command line or with cloud infrastructure)

## Alternative purposes

In Julia's design, these are all done by services instead

1. Code updates: a way to start up new definitions and update old ones
   * If we didn't have code updates, this would be less necessary, but you still need something to start things up
2. Software engineering: the manager handles network communication
   * Definition and variable notes communicate with (local) Kameo actor message
   * We don't have a distributed communication mechanism implemented yet, but Kameo can (in principle) do it
     * You send a message to an ActorRef, which is only local
     * There is something called RemoteActorRef for distributed communication
     * You have to statically know whether you're doing local vs. remote communication in Kameo (need to verify this)
3. Performance: special-casing local communication may be faster when definition/variable nodes are co-located, and managers are how we represent "where things are" and what is local

# Services
  * Currently, a service is an OS process
    * Eventually, we likely want services to support replication and sharding, which would break this identification
    * We should probably plan ahead so that this is not too onerous to change
  * In Julia's ongoing implementation, each service is an actor.  So communication and updates within the service don't use messages.
  * Local type knowledge

# To do:
 1. figure out appropriate abstraction and mechanism for network communication (with Kameo, or otherwise)

# Current status of Julia's implementation
 * what is runnable?
   * services & propagation is mostly complete
   * not code updates
   * not distributed (because ActorRefs have to be local)

This document defines the design for the Meerkat back end protocol version 1.0, separating out parts that are (potentially) modular units.

TODO: define messages involved in the protocols and their data types.  Eventually, define their sequencing precisely too (possibly in TLA+).

* **Data node.**  Either a variable or a definition.  A node is addressed by its name and the service it is part of.
  * This document does not consider tables; we will retain existing support for them but not focus on them in the Meerkat 1.0 implementation and paper.

* **Distributed data store update protocol.**  This protocol executes updates on the distributed data store, providing appropriate locking facilities to enable transactions.  Conceptually, it is executed by each distributed data node independently.

* **Process.** For efficiency purposes, several protocol elements may execute in the same process, which handles network communication for all of them.  In Meerkat 1.0, each process hosts one manager, any number of services, and a client.  A process is addressed by an IP address and port.

* **Distributed transaction protocol.** This protocol enables execution of distributed transactions, building on the update protocol above.  The Meerkat 1.0 implementation provides causal consistency and deadlock freedom while avoiding global synchronization.  Distributed transactions are executed by managers.

* **Update propagation.**  This protocol propagates updates from the distributed data store to clients.  The Meerkat 1.0 implementation provides glitch freedom.  The protocol is executed by data nodes (note that "clients" are also just collections of data nodes).
  * We may also provide livelock freedom, or may delay that until Meerkat 1.1.

* **Service.** A service is a programming abstraction grouping several data nodes that are deployed and managed as a unit.  For efficiency purposes, a service executes the data store update protocol and code update protocol for all of its data nodes.  A service is addressed with a process and a identifier unique to the process.
  * Eventually, we will want services to be replicated, in which case services will be addressed with a globally unique identifier and a lookup service (run by managers) will find an appropriate replica when a services is needed.

* **Code update protocol.** This protocol executes code updates on the distributed data store, supporting node addition, replacement, and deletion, and providing appropriate locking facilities to make updates atomic.  It is executed by each service independently, with any new service deployments executed by managers.

* **Manager.** A manager coordinates the execution of distributed transactions and code updates.  It also deploys new services as part of the code update protocol.

* **Client.** A client provides a UI for debugging and interacting with the user.  The initial UI will be a command line that displays variable and definition values and allows the user to execute transactions and code updates.
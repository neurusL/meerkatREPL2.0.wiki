# Formal model of language

## Interface between Meerkat semantics and historiographer

What Historiographer provides:
* atomic transactions for variable and code updates
  * atomic just for variables and defs read by the transaction itself
* partial order among transactions
* glitch-free propagation of updates to defs
  * each def sees all updates that affect it from a given transaction at once
  * each def sees updates in an order that follows the partial order over transactions

Possible abstract machine
 * state
   * set of transactions, with data:
     * pending or has executed
     * action code
     * if executed, what transactions it comes after (a partial order)
   * values for every variable and definition
   * for every definition, its code and the transactions it has seen (for verifying glitch freedom)
 * a "step" is either running a transaction or propagating an update
   * running a transaction T atomically does all of:
     * transaction T comes after a set S of other transactions, where S is the union of transactions seen by all variables that T transitively depends on
     * propagate the updates S to all definitions that T transitively depends on
     * update variables and code with the effect of T
   * propagating an update:
     * if a def D depends on a set of vars/defs S, and all elements of S have seen a transaction T that D has not seen, then D is updated to a value that includes the effects of T and all prior transactions

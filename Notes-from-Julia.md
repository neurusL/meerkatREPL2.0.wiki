Misc & liveness
---------------

Original paper: change messages are (v, P, R) -- new value, sets of (t, w) pairs P and R. t is transaction id, w is set of modified variables

Realization: the distinction between P & R is not important if we have ordered message delivery, merge them into a single R set
- ordered message delivery is a property of the actor system: when a node sends ANY message to another node, if it was sent after some other message, then it will be delivered after that other message
- before: (v1, P1, R1), (v2, P2, R2)
- now: (v1, Q1), (v2, Q2)
  - Q1 = P1 union R1, Q2 = P2 union R2
  - P1 = Q1
  - P2 = Q2 \ Q1

Realization: we can use vector clocks instead of R sets, which is helpful because there is concern that R sets could grow without bound (we'd have to figure out when it's safe to omit a previously-executed txn from the R set to solve this problem, or we can just switch to vector clocks)
- to solve without vector clocks: if all of the change messages propagating T2 include T1 in the requires set, then future change messages don't need to include T1 if they include T2
- these are ordered: { x: 1, y: 2 } < { x: 2, y: 3 }
- { x: 1, y: 2 } is neither before nor after { x: 2, y: 1 }
- vector clocks consist of an entry for each state variable mapping its name to its own version number which is incremented by one every time its value is written to.
- every state variable maintains a whole vector clock. It's updated every time a transaction which locked that variable commits.
- every definition maintains a vector clock for each input; when it sends out new values, it sends a merged vector clock of all of its inputs.

```
var x // { x: 1 }
var y // { y: 1 }
var z // { z: 1 }
def a = x + y // { x: 1, y: 1 }
def b = a + z // { x: 1, y: 1, z: 1 }

// do an action:
action { x := y + 1 }

var x // { x: 2, y: 1 }
var y // { x: 2, y: 1 }
var z // { z: 1 }
def a = x + y // { x: 2, y: 1 }
def b = a + z // { x: 2, y: 1, z: 1 }
```

Realization: Historiographer seems to have issues with liveness

Discovery: QPROP (didn't know about this before) looks a lot like Historiographer, especially now that we know vector clocks are equivalent. And it turns out they have the liveness issue too. https://arxiv.org/pdf/1902.00524 section C

Didn't find a satisfactory solution to liveness. Ideas:
- Send all possible orders? If you have an ordering conflict where input A sees T1->T2, and input B sees T2->T1, historiographer applies at the same time {T1,T2} without sending any intermediate state.
- Could we do something based on intermediate values not orders? does that generalize? go back to the old example around odd vs even versions

Service optimizations
---------------------

Want to write some more notes here.

Some documents
--------------

- Early notes on network nodes https://docs.google.com/document/d/1QJnCVgO36JhQEsboa2MVwqXOLWC3LPrWgX6FhCNHV54/edit?usp=sharing. This helps justify the desire for this optimization, it doesn't actually justify why it really works / is equivalent though.
- Outdated attempted protocol documentation https://docs.google.com/document/d/1oZFCzLQCPoAA_3Lc2OX89AGdp95dzSmu7rS9FGetEpA/edit?usp=sharing. It's outdated because it doesn't have the changes around PrepareCommit and Commit being split; instead locks are released with a single Release message.
- Other different outdated protocol docs https://docs.google.com/document/d/1VmBqQindHkSDmaNuVQ_vBsn-lRJ-Gg94hZ_G0UnRzrY/edit?usp=sharing.

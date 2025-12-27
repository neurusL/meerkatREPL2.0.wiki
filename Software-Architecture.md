This is a work-in-progress documentation of the architecture of the invpt/new-runtime reimplementation

# Actors

## Asserter

* Initial state: requests an exclusive-write lock on the service being tested -> LockRequested
* LockRequested: gets reads (Evaluator.visit_reads), makes a read request on each variable (directly on the service being tested) -> AwaitingValues
* AwaitingValues: gets and caches values; when all have arrived, evaluates the expression, asserts equal, asks service to prepare a commit -> PrepareRequested
* PrepareRequested: gets commit prepared message, sends commit message, stops
* Done: I don't fully understand this, looks like it might be a marker state that flags an error (by failing to match) if any messages that come in while another message is being processed.  Perhaps an Actor idiom?
# Welcome to the meerkatREPL2.0 wiki!

## Contributions for a first paper
 1) a new distributed protocol
    - vs. the 2015 implementation, it is distributed (therefore potentially more scalable)
    - vs. other reactive distributed protocols, it provides causal consistency & update
    - TODO: decide what the version 1.0 protocol will be, precisely, & write down an precise but abstract description of it
    - TODO: implement / evolve the code to follow this protocol
 2) semantics and theorems about the language and/or protocol
    - TODO: what are the theorems we would like to show?
 3) implementation & performance measure
    - TODO: think about benchmarks and what to compare against
      - compare against "similar" distributed protocols as implemented in competing tools/languages
        - similar means a close level of data consistency
        - we want to show competitive (or better) performance while also supporting code updates
        - measure cost of code updates
      - benchmarks
        - maybe some microbenchmarks to illustrate how particular situations are handled
        - need realistic benchmarks - motivated by real apps (and we should implement simple versions of the apps)
          - can we copy/adapt benchmarks from competing systems
            - e.g. the DREAM distributed reactive programming system
              - provide different consistency levels - full glitch freedom requires locking during propagation, so we could perform better
              - https://margara.faculty.polimi.it/papers/dream_debs14.pdf
              - another paper from the same project: "On the Semantics of Distributed Reactive Programming: The Cost of Consistency"
              - https://github.com/allprojects/dream-java
        - the realistic benchmarks should be "interesting" for performance
          - they require good performance (latency, throughput)
          - they stress characteristics of our protocol

### Other possible things to include, either in the first paper or in separate or follow-up papers
 * [possibly] Joao Santos's front end - or this could be published separately
 * other extensions
    - interoperation with existing components & infrastructure

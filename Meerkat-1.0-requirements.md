Things to consider
* Should Meerkat follow the [orthogonal persistence](https://github.com/mighty-gerbils/gerbil-persist/blob/master/persist.md) model?
* Eventually support replication of an existing service
* use "export" as JavaScript does?  or "publish"?  or "public"?
* discovery service?  "find me service Example1" -- common in microservices - register the name of the instance
  * connecting to the discovery service is a URL - a configuration
  * this would be a natural first part of a distributed virtual machine
  * actually: once we have tables (importantly: that can hold service references), a discovery service is relatively easy to implement as a component.
* import vs. connect.  import is definitions, a module thing?  vs. connect is to an instance
* "how" as well as "what" for connections - e.g. JSON over HTTP
* "monitor" vs "watch"
* "do" is implicit in a browser button
* Joao's original vision: where execution happens is implicit, not specified.  Information flow, permissions, performance could determine this.  Joao had a student who worked on this.  Do services determine where computations happen?  But a service is logical.  Data does have to live somewhere, but it can be replicated.

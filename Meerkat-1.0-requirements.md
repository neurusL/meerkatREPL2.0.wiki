# Language Design

## 0.1 Core constructs: expressions, services, definitions, variables, and tests

Meerkat supports the definition of services with variable and definition members.  Members can be marked `pub` to make them accessible from outside the service.  The expression language supports actions, arithmetic expressions, variables, constants, and functions.  Actions consist of a sequence of statements, each of which is an assignment or a `do` statement that composes another action.

```
service S {
    var x = 0;

    pub def inc_x = action { x = x + 1; };

    pub def y = x + 1;

    pub def inc_x_add = fn z => action { do inc_x; x = x + z; };
}
```

A REPL supports expression and statement evaluation.  Expressions evaluate to a value, which is printed.  Statements may include do statements as well as let-bound variables.  Expressions include service instantiation and member access:

```
service Service1 {
    var x = 0;
    pub def inc_x = action { x = x + 1 }
    pub def y = x + 1;
}

let s1 = new Service1();

s1.y;                   // prints 1
do s1.inc_x;
s1.y;                   // prints 2
```

A `test` construct allows tests for a service to be defined.  Tests consist of a sequence of statements that may reference variables and definitions from the service, an implicit instance of which is created for the test.  Statements may be either `do` or may `assert` some boolean condition.

```
@test(S) {
    assert(x > -1);
    assert(y==1);
    do action { x = x + 1; };
    do inc_x;
    assert(x > 0);
    assert(y==3);
    do inc_x_by(3);
    assert(y==6);
}
```


## 0.2 Distributed Constructs

When the REPL starts, it begins listening at a socket.  let-bound values marked with `pub` are made available for external access.

```
// based on the definition of Service1, above
// we execute this code on machine1, which listens at machine1.example.com:PORT
pub let s1 = new Service1();
do s1.inc_x;

// then on machine2, we execute:
let s1 = connect("machine1.example.com:8100/s1");

s1.y;                   // prints 2
do s1.inc_x;
s1.y;                   // prints 3

service Service2(s) {
    pub def z = s.y * 2;
}

let s2 = Service2(s1);
monitor s2.z;           // prints "s2.z = 6"
do s1.inc_x;            // prints "s2.z = 8"
```

# Things to consider

* What is the failure model?  perhaps something like do <action> except <failure-handler>?
* Should Meerkat follow the [orthogonal persistence](https://github.com/mighty-gerbils/gerbil-persist/blob/master/persist.md) model?
* Eventually support replication of an existing service
* use "export" as JavaScript does?  or "publish"?  or "public"?
* discovery service?  "find me service Example1" -- common in microservices - register the name of the instance
  * connecting to the discovery service is a URL - a configuration
  * this would be a natural first part of a distributed virtual machine
  * actually: once we have tables (importantly: that can hold service references), a discovery service is relatively easy to implement as a component.
* import vs. connect.  import is definitions, a module thing?  vs. connect is to an instance
* connect probably returns a dyn type
* "how" as well as "what" for connections - e.g. JSON over HTTP
* "monitor" vs "watch"
* "do" is implicit in a browser button
* Joao's original vision: where execution happens is implicit, not specified.  Information flow, permissions, performance could determine this.  Joao had a student who worked on this.  Do services determine where computations happen?  But a service is logical.  Data does have to live somewhere, but it can be replicated.

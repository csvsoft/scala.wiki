## Why Web Flux?
The need for a non-blocking web stack to handle concurrency with small number of threads.

Functional API - continuation-style api allows composing asynchronous logic in a declarative way.

Reactive and non-blocking generally do not make applications run faster. 

The key benefits of reactive and non-blocking is the ability to scale with a small number of threads and less memory.

## Reactive
Reactive refers to a programming model that is built on reacting on the changes, events, notifications.

### Reactive Streams 
Reactive Streams is a small spec that defines the interactions between asynchronous components with back pressure.

It is of interests of libraries and infrastructure components but less useful as an application API, since it is too low level.

## Reactive Library 
Reactor is the reactive library of choice for Spring WebFlux. There are other reactive libraries e.g. RxJava



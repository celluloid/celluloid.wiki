There is an effort to bring better Actor composition and improve the situation surrounding supervision. 

* A discussion is being had at: https://groups.google.com/d/msg/celluloid-ruby/Rd2AurcPNpo/xejk2OT3zwEJ
* A related discussion is at: https://groups.google.com/d/msg/celluloid-ruby/CorZvgSL3OM/8L4Q0fFYpJ0J
* We had a discussion which was recorded on YouTube: https://www.youtube.com/watch?v=-n-67dXegNI

The goal of this effort is to solve some systemic problems identified by many people over the course of using and developing Celluloid and its companion libraries. A lot of these ideas are already present in Erlang and Akka.

We want to maintain the simplicity of Celluloid, while gaining some of the stability and flexibility of Erlang and Akka respectively. 

## Issues

* Supervision: the current mechanism is often misunderstood and can be unwieldy to use
* Fault tolerance: dealing with Actor death is currently a manual process
* Identification: there is currently a global namespace for Actor names
* Encapsulation: when testing, it is tricky to maintain a sub-graph of Actors to test

## Proposal

The progress is being tracked in [Trello](https://trello.com/board/core-ideas/51bf73c13e90eb241f000bc8). 
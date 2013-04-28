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

1. Enable autostart by default
1. Extract an ActorRef from ActorProxy to enable easier reasoning about addressing Actors
  * This might require extracting an ActiveObject subclass from Actor
1. Complete dead-letter system across all Mailbox implementation
  * Currently, when a mailbox is dead we raise an error. No exceptions should be raised (?)
1. Introduce an ActorSystem which encapsulates all of the currently global structures
  * Map all global methods to this instance
  * How do libraries know which ActorSystem to insert themselves into? re: Rails plugins
  * Should shutdown of an Actor pool confirm that all of its Threads are dead?
  * A new ThreadGroup for each ActorSystem
1. Add sender to messages to allow for redirection of replies
  * This is primarily useful for dumb Routers
1. Unify Supervisor into Actor
  * This does not require changing the registry hierarchy at this state
1. Introduce supervision strategy for each Actor
  * What is the default?
  * Is restart a valid strategy?
1. Create an Actor registry hierarchy
  * Separate supervision trees for system- and user-space
  * Should this add the concept of global addresses and names? re: DCell
1. Automatic linking such that a crash signals the Actor which created it
1. Replace Pool with an Actor which uses a Router to dispatch transparently
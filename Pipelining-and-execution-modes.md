By default Celluloid uses "ATOM Mode" (see [[Glossary]]). In ATOM mode, Celluloid actors will "pipeline" work, meaning that in cases where they might execute a "blocking" call, they will continue processing incoming requests as opposed to waiting for the call to complete. This approach prevents the type of deadlocks you might ordinarily encounter in actor RPC systems such as Erlang or Akka.

Celluloid creates a new "task" for each incoming message which, by default, creates a new Fiber for that message to be dispatched inside of. This allows Celluloid to provide synchronous-looking APIs with nonblocking behavior underneath. The following things will suspend the current "task" and allow other tasks to run:

* Making a synchronous call from one actor to another
* Waiting for the result of a [future](Futures)
* Waiting for a [condition](Conditions)
* Receiving a raw asynchronous message using the [`receive`](Protocol interaction) method
* Sleeping using `Celluloid#sleep` (the default `sleep` for all Celluloid actors)
* Any I/O operations when using [Celluloid::IO](https://github.com/celluloid/celluloid-io) or [Celluloid::ZMQ](https://github.com/celluloid/celluloid-zmq)

The pipelined execution mode can be confusing and counterproductive in certain cases. Perhaps you really do want to block all incoming requests to an actor while it's waiting on one of the things above because you need to preserve the ordering of incoming messages. If so, you can use [[exclusive]] mode which guarantees that an actor will block on any of the above things until it is completed.
Celluloid executes blocks in the _receiver's_ context. This means that all state which the block closes over is being shared across threads, which leads to the potential for concurrent mutation errors.

The safest way to avoid these errors is to not reference anything from the outer scope inside your block. While in some ways this defeats the purpose of closures, making Celluloid and blocks play nicely is quite difficult and being able to have blocks at all is a luxury. If you do insist upon using state from the outer scope (i.e. another actor) in your block, please make sure no mutation of this state is happening after the actor is created.

Blocks are presently not supported by [DCell](https://github.com/celluloid/dcell), the distributed version of Celluloid. This is because DCell depends on Ruby Marshal as its wire protocol, and Ruby presently has no standard format for marshaling Procs, which would be the only way DCell could send blocks over the wire. Future versions will hopefully be able to support blocks by running them in the _caller's_ context (i.e. it will need to round trip via Marshal/0MQ over the wire each time a block is called)

## Proposal for fixing blocks

There is a WIP branch which is aiming to fix this problem and bring the safety guarantees of Celluloid to blocks. 

See [#55](https://github.com/celluloid/celluloid/pull/55) and [#104](https://github.com/celluloid/celluloid/pull/104)

### Strategy

By intermediating the blocks passed between Actors, this branch eliminates the leakage of lexical and object scopes between Actors. 
It does not introduce asynchronous yielding and requires a new roundtrip between the Actors involved. 

One thought is to first unify `Task.suspend` into `Actor.suspend` (or perhaps `Celluloid.suspend`) to simplify the logic surrounding suspending the current Actors task. 

### New concepts

A new set of messages are introduced to facilitate calling blocks and returning block responses. 
* `BlockCall`: this message is sent to an Actor whenever a block is being invoked. 
  It contains an ID or reference to the block on the receiving Actor. 
  This may fail if the block is no longer allowed to be called. See below for restrictions. 
* `BlockResponse`: this message is sent from an Actor whenever a block has completed execution. 
  It contains a reference to the BlockCall and the return value. 
* `BlockProxy`: this object wraps the original block and sending Actor and emits a proxy Proc upon calling `#to_proc`. This Proc will call back to the sending Actor. 

It is possible that unification of SyncCall with BlockCall can be achieved. 

    block call -> block response == sync call -> success/error response

### Between Actors

Blocks invoked between Actors should behave the same. 
A facility for providing the existing behavior may be required. 

The main question is how long the blocks remain able to be called. 
Several use cases require long lived callbacks which may benefit from the ability to explicitly GC the block. 

### From outside of Actors or within exclusive mode

Several complications are introduced especially in exclusive mode or calls originating from outside of actors. 
This is because exclusive mode doesn't have a task which can be suspended. 

If a message is received and is associated with the Actor's current task, the Actor should handle the message. 

* sync call can be invoked until the call completes
* async call raises if block is passed
* future call raises if block is passed
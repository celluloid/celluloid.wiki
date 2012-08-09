Everytime you do MyActor.new within Celluloid, in the background you are spawning a new native thread. However, when a regular sequential object goes out of scope, the garbage collector will automatically clean it up for you. This is not the case with actors: if they go out of scope, they will continue running and never be garbage collected.

This means when you're done with an actor, you need to terminate it explicitly:

```ruby
actor = MyActor.new
...
actor.terminate
```

The `terminate` method sends a system message to an actor requesting that it gracefully terminate. 
You may be familiar with tools like Monit or God which keep an eye on your
applications and restart them when they crash. Celluloid supervisors work in
a similar fashion, except instead of monitoring applications, they monitor
individual actors and restart them when they crash. Crashes occur whenever
an unhandled exception is raised anywhere within an actor.

To supervise an actor, start it with the _supervise_ method. Using the Sheen
class from the [[basic usage]] example:

```ruby
>> supervisor = Sheen.supervise "Charlie Sheen"
 => #<Celluloid::Supervisor(Sheen) "Charlie Sheen">
```

This created a new Celluloid::Supervisor actor, and also created a new Sheen
actor, giving its initialize method the argument "Charlie Sheen". The
_supervise_ method has the same method signature as _new_. However, rather
than returning the newly created actor, _supervise_ returns the supervisor.
To retrieve the actor that the supervisor is currently using, use the
Celluloid::Supervisor#actors method:

```ruby
>> supervisor = Sheen.supervise "Charlie Sheen"
 => #<Celluloid::Supervisor(Sheen) "Charlie Sheen">
>> charlie = supervisor.actors.first
 => #<Celluloid::Actor(Sheen:0x00000100a312d0)>
```

Supervisors can also automatically put actors into the actor _registry_ using
the supervise_as method:

```ruby
>> Sheen.supervise_as :charlie, "Charlie Sheen"
 => #<Celluloid::Supervisor(Sheen) "Charlie Sheen">
>> charlie = Celluloid::Actor[:charlie]
 => #<Celluloid::Actor(Sheen:0x00000100a312d0)>
```

In this case, the supervisor will ensure that an actor of the Sheen class,
created using the given arguments, is always available by calling
Celluloid::Actor[:charlie]. The first argument to *supervise_as* is the name
you'd like the newly created actor to be registered under. The remaining
arguments are passed to initialize just like you called _new_.

**See Also:**

* [[Supervision-Groups]]: supervise multiple actors (or other groups)
* [[Registry]]: name actors
* [Celluloid::Supervisor](http://rubydoc.info/gems/celluloid/frames/Celluloid/Supervisor): YARD documentation
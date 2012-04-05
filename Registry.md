Celluloid lets you register actors so you can refer to them symbolically. You can register Actors using Celluloid::Actor[]:

```ruby
>> james = JamesDean.new
 => #<Celluloid::Actor(JamesDean:0x80c27ce0)>
>> Celluloid::Actor[:james] = james
 => #<Celluloid::Actor(JamesDean:0x80c27ce0)>
>> Celluloid::Actor[:james]
 => #<Celluloid::Actor(JamesDean:0x80c27ce0)>
```

The Celluloid::Actor constant acts as a hash, allowing you to register actors under the name of your choosing, and access actors by name rather than reference. This is important because actors may crash. If you're attempting to reference an actor explicitly by storing it in a variable, you may be holding
onto a reference to a crashed copy of that actor, rather than talking to a working, freshly-restarted version.

Once registered to the registry actor knows its own name. It may be retrieved via Celluloid::Actor#name (currently in only in master branch).

The main use of the registry is for interfacing with actors that are automatically restarted by supervisors when they crash.

Also keep in mind: if you're working within a class in which you've included Celluloid, you don't need to use Celluloid::Actor#[], you can simply use Actor#[].

**See Also:**

* [[Linking]]
* [Celluloid::Registry](http://celluloid.github.com/Celluloid/Registry.html)
Celluloid lets you register actors so you can refer to them symbolically.
You can register Actors using Celluloid::Actor[]:

    >> james = JamesDean.new
     => #<Celluloid::Actor(JamesDean:0x80c27ce0)>
    >> Celluloid::Actor[:james] = james
     => #<Celluloid::Actor(JamesDean:0x80c27ce0)>
    >> Celluloid::Actor[:james]
     => #<Celluloid::Actor(JamesDean:0x80c27ce0)>

The Celluloid::Actor constant acts as a hash, allowing you to register actors
under the name of your choosing, and access actors by name rather than
reference. This is important because actors may crash. If you're attempting to
reference an actor explicitly by storing it in a variable, you may be holding
onto a reference to a crashed copy of that actor, rather than talking to a
working, freshly-restarted version.

The main use of the registry is for interfacing with actors that are
automatically restarted by supervisors when they crash.

See Also: [[Linking]]
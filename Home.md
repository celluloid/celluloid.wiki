Welcome to the Celluloid Wiki. Below is the Celluloid API documentation. Be sure to check out the [Celluloid YARD documentation](http://celluloid.github.com) for more specifics on the API.

### API Features
* [[Futures]]: request a method call (or compute a block) and get the result later
* [[Supervisors]]: monitor an actor and restart it when it crashes
* [[Linking]]: link actors together so they receive each other's exit messages
* [[Registry]] give your actors a name so other actors can find them
* [[Applications]]: launch and supervise groups of actors (or other applications)
* [[Signaling]]: allows you to wait for events. When they happen, you can signal all methods waiting
* [[Protocol Interaction]]: send and receive raw asynchronous messages between actors
* [[Celluloid::IO]]: allows methods to block on IO objects inside of actors without blocking the entire actor
* [[Logging]]: configure Celluloid's logger to log to files or elsewhere
* [[Gotchas]]: learn to avoid common mistakes when using Celluloid
* [[Thread Safety Notes]]: learn about how to tell if a particular gem is thread-safe
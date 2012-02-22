Welcome to the Celluloid Wiki. Below is documentation on the various features of Celluloid:

* [[Basic Usage]]: learn the basics of Celluloid
* [[Frequently Asked Questions]]: a hopefully up-to-date list of common questions
* [[Futures]]: request a method call (or compute a block) and get the result later
* [[Supervisors]]: monitor an actor and restart it when it crashes
* [[Linking]]: link actors together so they receive each other's exit messages
* [[Registry]]: give your actors a name so other actors can find them
* [[Groups]]: launch and supervise groups of actors (or other groups)
* [[Signaling]]: allows you to wait for events. When they happen, you can signal all methods waiting
* [[Exclusive]]: avoid deferring to the scheduler when waiting on other actors or system events
* [[Timers]]: run a method after a given amount of time
* [[Protocol Interaction]]: send and receive raw asynchronous messages between actors
* [[Logging]]: configure Celluloid's logger to log to files or elsewhere
* [[Blocks]]: notes on how Celluloid handles blocks
* [[Gotchas]]: learn to avoid common mistakes when using Celluloid
* [[Thread Safety Notes]]: learn about how to tell if a particular gem is thread-safe

API documentation (YARD):

* [Celluloid (Module)](http://celluloid.github.com/yard/Celluloid.html): Celluloid's primary API
* [Celluloid::ClassMethods](http://celluloid.github.com/yard/Celluloid/ClassMethods.html): Class methods added to classes which include Celluloid
* [All Celluloid classes](http://celluloid.github.com/yard/class_list.html)
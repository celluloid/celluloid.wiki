## Getting Started

* [[Basic Usage]]: learn the basics of Celluloid
* [[Frequently Asked Questions]]: a hopefully up-to-date list of common questions
* [[Actor Lifecycle]]: unlike regular objects, actors aren't garbage collected! Learn how to manage them
* [[Pipelining and Execution Modes]]: Celluloid guarantees only one method runs at a time but can reorder work. Learn how!
* [[Structuring Programs]]: When should you use actors versus regular objects?
* [[Gotchas]]: learn to avoid common mistakes when using Celluloid

## Features
* [[Futures]]: request a method call (or compute a block) and get the result later
* [[Linking]]: link actors together so they receive each other's exit messages
* [[Registry]]: give your actors a name so other actors can find them
* [[Supervisors]]: monitor an actor and restart it when it crashes
* [[Supervision Groups]]: launch and supervise groups of actors (or other groups)
* [[Pools]]: create fixed-sized pools of actors for background job processing
* [[Exclusive]]: avoid deferring to the scheduler when waiting on other actors or system events
* [[Timers]]: run a method after a given amount of time
* [[Protocol Interaction]]: send and receive raw asynchronous messages between actors
* [[Finite State Machines]]: use finite state machines to control logic
* [[Notifications]]: publish/subscribe notifications between actors
* [[Conditions]]: ConditionVariable-like event signaling inside of or between actors
* [[Finalizers]]: Run methods when actors terminate to handle shutdown

## Resources

* [[Logging]]: configure Celluloid's logger to log to files or elsewhere
* [[Blocks]]: notes on how Celluloid handles blocks
* [[Thread Safety Notes]]: learn about how to tell if a particular gem is thread-safe
* [[Projects Using Celluloid]]: using Celluloid? Tell people here
* [[Tutorials]]: list of tutorials touching on Celluloid
* [[Glossary]]: A guide to Celluloid terminology
* [[Roadmap]]: Release milestones and upcoming features
* [[GSoC Ideas]]: Ideas for Google Summer of Code 2013
* [[Elsewhere on the internet]]: Useful links about Celluloid

## API Documentation

* [YARD Documentation](http://rubydoc.info/gems/celluloid/frames): Main documentation site
* [Celluloid (Module)](http://rubydoc.info/gems/celluloid/Celluloid): Celluloid's primary API
* [Celluloid::ClassMethods](http://rubydoc.info/gems/celluloid/Celluloid/ClassMethods): Class methods added to classes which include Celluloid
* [All Celluloid classes](http://rubydoc.info/gems/celluloid/index)
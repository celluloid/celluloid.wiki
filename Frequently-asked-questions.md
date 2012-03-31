## Q: My program written with Celluloid just exits when I run it. What gives?
A: If you build a program entirely with Celluloid actors that are running in their own threads, there may be nothing for Ruby's main thread to do. However, the way Ruby is designed, if the main thread exits, all the background threads exit.

The simplest thing to do is to simply sleep the main thread, which allows all of the Celluloid actors to continue to run:

```ruby
sleep
```

However, a better solution is to leverage Celluloid's supervision tree feature, and build a [Celluloid::Group](Groups) whose watchdog you can run in the foreground. Instead of just sleeping the main thread, you can define the toplevel group of a supervision tree as a class, then do:

```ruby
MyGroup.run
```

which will run the toplevel supervisor for your application in the main thread.

## Q: How do I silence the logger?  
A: ```Celluloid.logger = nil``` (although you should probably at least consider logging to a file)

## Q: How do I define a finalizer for an actor?
A: Celluloid will call the ```#finalize``` instance method on your actor during shutdown if it's defined

## Q: How can I use a custom exception notifier like Airbrake?
A: ```Celluloid.exception_handler { |ex| MyNotifier.notify(ex) }```

## Q: How can I raise an exception in the caller without crashing the receiver?
A: ```abort MyException.new("you f'd up, not me!")```
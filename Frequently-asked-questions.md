## Q: How do I silence the logger?  
A: ```Celluloid.logger = nil``` (although you should probably at least consider logging to a file)

## Q: How do I define a finalizer for an actor?
A: Celluloid will call the ```#finalize``` instance method on your actor during shutdown if it's defined

## Q: How can I use a custom exception notifier like Airbrake?
A: ```Celluloid.exception_handler { |ex| MyNotifier.notify(ex) }```

## Q: How can I raise an exception in the caller without crashing the receiver?
A: [```abort MyException.new("you f'd up, not me!")```](http://celluloid.github.com/wiki/Celluloid.html#abort-instance_method)
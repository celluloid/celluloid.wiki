## Q: How do I silence the logger?  
A: ```Celluloid.logger = nil```

## Q: How can I raise an exception in the caller without crashing the receiver?
A: [```abort MyException.new("you f'd up, not me!")```](http://celluloid.github.com/Celluloid.html#abort-instance_method)
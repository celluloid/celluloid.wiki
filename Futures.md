Futures allow you to request a computation and get the result later. There are two types of futures supported by Celluloid: method futures and block futures. Method futures work by invoking the _future_ method on an actor. This method is analogous to the typical _send_ method in that it takes a method name,
followed by an arbitrary number of arguments, and a block. Let's invoke the report method from the charlie object from the [[basic usage]] example using a future:

```ruby
>> future = charlie.future :report
 => #<Celluloid::Future:0x000001009759b8>
>> future.value
 => "Charlie Sheen is winning!"
```

The call to charlie.future immediately returns a [Celluloid::Future](http://celluloid.github.com/Celluloid/Future.html) object, regardless of how long it takes to execute the "report" method. To obtain the result of the call to "report", we call the [Celluloid::Future#value](http://celluloid.github.com/Celluloid/Future.html#value-instance_method) method of the future object. This call will block until the value returned from the method call is available (i.e. the method has finished executing). If an exception occured during the method call, the call to future.value will reraise the same exception.

Futures also allow you to background the computation of any block:

```ruby
>> future = Celluloid::Future.new { 2 + 2 }
 => #<Celluloid::Future:0x000001008425f0>
>> future.value
 => 4
```

### Gotchas

One thing to be aware of when using futures: always make sure to obtain the value of any future you make. Futures create a thread in the background which will continue to run until the future's value is obtained. Failing to obtain the value of futures you create will leak threads. This is a known issue that
will hopefully be addressed in a future version of Celluloid.
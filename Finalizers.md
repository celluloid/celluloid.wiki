Use the `finalizer` class method to define a method to be called when an actor exits:

```ruby
class Foo
  include Celluloid
  finalizer :my_finalizer

  def my_finalizer
    ...
  end
end
```


It's recommended that you **do not** place massive amounts of complicated logic in finalizers, or do complex interactions with other actors. Finalizers should be short and simple and to the point and be guaranteed to complete relatively quickly. Abusing finalizers is a great way to ensure that your Celluloid programs will not shut down correctly.

## Calling other actors

If you call another actor in a finalizer, you must do so asynchronously. This is because synchronous calls will not be able to "return" to the current context as the mailbox of the current actor is shut down.

```ruby
class Foo
  include Celluloid
  finalizer :my_finalizer

  def my_finalizer
     Actor[:server].some_method # not good, will break
     Actor[:server].async.some_method # OK, will work
  end
end 
```

## Errata

* Finalizers are not called if you use `Celluloid.kill(actor)`
* Presently only one finalizer is allowed. Future versions of Celluloid may allow multiple finalizers

## Deprecations

Celluloid previously let you simply use `def finalizer` to define a finalizer. You must now explicitly define your finalizers using the class method. 
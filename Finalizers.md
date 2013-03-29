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

## Errata

* Finalizers are not called if you use `Celluloid.kill(actor)`
* Presently only one finalizer is allowed. Future versions of Celluloid may allow multiple finalizers

## Deprecations

Celluloid previously let you simply use `def finalizer` to define a finalizer. You must now explicitly define your finalizers using the class method. 
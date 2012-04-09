### NOTE: This feature is available in HEAD only!

Celluloid provides a generalized worker pool via the `Celluloid::Worker` module. All workers run in their own thread, so Celluloid::Worker is a great way to manage a thread pool with a fixed level of parallelism (e.g. one thread per CPU)

To declare a worker, include `Celluloid::Worker` into your class. Please be aware that by doing so, you will also be including Celluloid and promoting your actor to a concurrent Celluloid object running in its own thread (but that's the point, of course)

```ruby
class MyWorker
  include Celluloid::Worker

  def add_one(number)
    # roflscale computation goes here
    number + 1
  end
end
```

To create a pool of workers, call the `pool` class method on your worker class:

```ruby
pool = MyWorker.pool
```

The pool method also accepts options:

```ruby
pool = MyWorker.pool(size: 9000, args: [:foo, :bar, :baz])
```

The available options are:

- ***size***: number of workers in the pool (minimum 2). Defaults to `Celluloid.cores` (number of CPU cores in the system) or 2 on single-core systems
- ***args***: arguments to pass along to MyWorker.new when creating a worker

To execute a method within the pool, use:

```ruby
i_am_three = pool.add_one(2)
```

The pool will automatically check out and delegate the requested method to a worker.

Using a synchronous method call is fine if you have many actors accessing the pool concurrently. However, if you would like to use the worker pool to execute work in parallel, you can't use synchronous calls, as by design they block until they complete.

To load the pool up with jobs to do, we must use futures or async calls.

Futures can be used to retrieve the value of a given method after it's been executed:

```ruby
(0..10).to_a.map { |n| pool.future(:add_one, n) }
```

Async calls can be used for "fire and forget" work processing:

```ruby
(0..10).to_a.each { |n| pool.add_one!(n) }
```

### Got GIL?

If you are using JRuby or Rubinius, Celluloid::Worker will distribute work being done in Ruby code across multiple CPU cores.

However, if you are using MRI/YARV, this isn't the case, because this interpreter has a global interpreter lock which prevents parallel execution of Ruby threads. This is fine if you are doing parallel I/O, but it is not the case if you are trying to do parallel computation.

### Fault tolerance

Unhandled exceptions within a worker will crash a worker, and the exception will also be raised in the caller. However, you don't need to worry about the worker crashing. The pool will automatically start new workers to replace ones that crash. This means that things like stale persistent network connections can be tolerated when they cause crashes in workers, because new workers will make new connections when they are spawned to replace crashed workers.
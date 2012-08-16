### NOTE: Exclusive mode is a power user feature that can potentially lead to deadlocks if used improperly. Use at your own risk!

By default, Celluloid will pipeline method execution, i.e. Celluloid will continue processing incoming method requests even if the methods that are currently executing are blocked on things like requests to other actors, timers, or signals. This behavior is known as [ATOM Mode](Glossary).

This pipelining prevents most deadlocks at the cost of a loss of guarantees around ordering. If you absolutely must enforce a particular ordering of events, you can use the `exclusive` method within Celluloid to enable [Erlang Mode](Glossary) receive, where events that may block the current actor indefinitely suspend all execution of other methods until they complete.

Example
-------

```ruby
  class Worker
    include Celluloid

    def initialize(name)
      @name = name
    end

    def work
      log "Working really hard."
    end

    def wait(name, worker)
      log "Issuing blocking call to #{name}."
      worker.wait_for(1)
      log "Blocking call returned."
    end

    def wait_for(time)
      log "Waiting for #{time} seconds."
      Kernel.sleep time
      log "Done waiting."
    end

    def log(message)
      puts ("%s [%s] %s" % [
        Time.now.strftime("%H:%M:%S"), @name, message
      ])
    end
  end

  w1 = Worker.new("worker_1")
  w2 = Worker.new("worker_2")
  w1.wait!("worker_2", w2)
  w1.work!

  sleep 3 # Wait until all threads finish.
```

Running this code gives us:

```plain
14:44:53 [worker_1] Issuing blocking call to worker_2.
14:44:53 [worker_1] Working really hard.
14:44:53 [worker_2] Waiting for 1 seconds.
14:44:54 [worker_2] Done waiting.
14:44:54 [worker_1] Blocking call returned.
```

As you can see, **worker_1** starts working immediately after first message issues a blocking call. This can be unexpected if you come from a different background, like Akka or Erlang.

To make actor block until that synchronous request is done, we need to use an **#exclusive** block. All synchronous requests within **#exclusive** block actor totally until that sync call returns.

Lets modify part of our code:

```ruby
  def wait(name, worker)
    exclusive do
      log "Issuing blocking call to #{name}."
      worker.wait_for(1)
      log "Blocking call returned."
    end
  end
```

And run it again:

```plain
14:47:58 [worker_1] Issuing blocking call to worker_2.
14:47:58 [worker_2] Waiting for 1 seconds.
14:47:59 [worker_2] Done waiting.
14:47:59 [worker_1] Blocking call returned.
14:47:59 [worker_1] Working really hard.
```

As we can see **worker_1** started working only after blocking call has returned.
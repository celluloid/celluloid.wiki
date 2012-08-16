### NOTE: Exclusive mode is a power user feature that can potentially lead to deadlocks if used improperly. Use at your own risk!

By default, Celluloid will pipeline method execution, i.e. Celluloid will continue processing incoming method requests even if the methods that are currently executing are blocked on things like requests to other actors, timers, or signals. This behavior is known as [ATOM Mode](Glossary).

This pipelining prevents most deadlocks at the cost of a loss of guarantees around ordering. If you absolutely must enforce a particular ordering of events, you can use the `exclusive` method within Celluloid to enable [Erlang Mode](Glossary) receive, where events that may block the current actor indefinitely suspend all execution of other methods until they complete.

Example
-------

```ruby
class Worker
  include Celluloid
  include Celluloid::Logger

  def initialize(name)
    @name = name
  end

  def work
    info "Working really hard."
  end

  def wait(name, worker)
    info "Issuing blocking call to #{name}."
    worker.wait_for(1)
    info "Blocking call returned."
  end

  def wait_for(time)
    info "Waiting for #{time} seconds."
    sleep time
    info "Done waiting."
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

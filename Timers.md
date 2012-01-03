All Celluloid actors contain a timer subsystem which can be used to schedule timed events. This can be extremely useful for adding timeouts or other time-dependent features to your actors.

The simplest way to do this is with the [Celluloid#after](http://celluloid.github.com/Celluloid.html#after-instance_method) method:

```ruby
class TimerExample
  include Celluloid
  attr_reader :fired, :timer

  def initialize
    @fired = false
    @timer = after(3) { puts "Timer fired!"; @fired = true }
  end
end
```

In this example, *after* waits 3 seconds then calls the given block, even though the call to initialize and vicariously TimerExample.new will have already returned. The call to *after* returns a [Celluloid::Timer](http://celluloid.github.com/Celluloid/Timer.html) object that can be used to introspect on or cancel a pending timer object.
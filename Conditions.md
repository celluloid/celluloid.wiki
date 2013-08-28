Conditions are a more object-oriented replacement for Celluloid's previous [[Signaling]] feature.

More documentation coming soon!

An [example](https://github.com/adhearsion/ruby_ami/blob/8228f3c8de939355ff7014a5aa33de57dff2f8e1/lib/ruby_ami/stream.rb#L60) exists in the Ruby AMI code of the Adhearsion project. 

## Wait for Async Responses
A common question for new Celluloid users is how to wait for a response from an async task. One methodology includes using Notifications to subscribe to a response. A second way of accomplishing this goal is to use a Condition variable and wait on its signal.
```ruby

require 'rubygems'
require 'celluloid/autostart'

class Foo
  include Celluloid
  
  def execute(x, y, blk)
    sleep 2
    blk.call(x + y)
  end
  
end


class Bar
  include Celluloid
  
  def test_condition(foo)
    condition = Celluloid::Condition.new
    
    blk = lambda do |sum|
      condition.signal(sum)
    end
    
    foo.async.execute(3, 4, blk) 
    
    puts "Waiting for foo to complete its execution..."
    wait_result = condition.wait
    puts "wait_result [#{wait_result}]"
    nil
  end
end

f = Foo.new
b = Bar.new

b.test_condition(f)

# $ ruby condition_test.rb 
# Waiting for foo to complete its execution...
# wait_result [7]
# D, [2013-08-28T08:52:08.640000 #11944] DEBUG -- : Terminating 6 actors...
# D, [2013-08-28T08:52:08.660000 #11944] DEBUG -- : Discarded message (mailbox is dead): #<Celluloid::ExitEvent:0x1f365623>
# D, [2013-08-28T08:52:08.671000 #11944] DEBUG -- : Discarded message (mailbox is dead): #<Celluloid::TerminationRequest:0x2fcb3c7b>
# D, [2013-08-28T08:52:08.675000 #11944] DEBUG -- : Discarded message (mailbox is dead): #<Celluloid::ExitEvent:0x194adead>
```
The call to `condition.wait` suspends the task running the `Bar#condition_test` method. When `Foo#execute` completes its work, it calls the lambda (or block or Proc). The call to `condition.signal` takes a single argument to return its results back to any tasks that are suspended in `wait`.

Note that there may be multiple actors or methods waiting on the same Condition. A signal is broadcast to all of them.

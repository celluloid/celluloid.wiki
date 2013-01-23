# built-in FSM module

Description of the built-in Celluloid::FSM module here...

# rtwomey/stately gem


# pluginaweek/state_machine gem


# slagyr/statemachine gem

The statemachine gem has been around for several years and is quite mature. It's primary difference from the state_machine gem is the ability to swap "context" references so that you can have different behavior for the same events depending upon the current state.

There is no out-of-the-box support for Celluloid in the statemachine gem. There are two approaches to making the statemachine objects into actors.

### Re-open the class
```ruby

require 'statemachine'
require 'celluloid'

module Statemachine
  class Statemachine
    include Celluloid
  end
end


class VendingMachineContext

  def activate
    puts "activating"
  end

  def release(product)
    puts "releasing product: #{product}"
  end

  def refund
    puts "refunding dollar"
    raise "Can't refund the dollar."
  end

  def sales_mode
    puts "going into sales mode"
  end

  def operation_mode
    puts "going into operation mode"
  end

end

vending_machine = Statemachine.build do
  state :waiting do
    event :dollar, :paid, :activate
    event :selection, :waiting
    on_entry :sales_mode
    on_exit :operation_mode
  end
  trans :paid, :selection, :waiting, :release
  trans :paid, :dollar, :paid, :refund
  context VendingMachineContext.new
end

vending_machine.dollar
vending_machine.dollar
vending_machine.selection "Peanuts"
```

This technique works just fine, however the backtraces and error messages provided are a bit too generic. 

```

going into sales mode
going into operation mode
activating
refunding dollar
E, [2013-01-20T10:19:41.887161 #26711] ERROR -- : Statemachine::Statemachine crashed!
RuntimeError: Can't refund the dollar.
	/tmp/state.rb:23:in `refund'
	kernel/common/method.rb:56:in `call'
	/Users/cremes/dev/mygit/rubinius/gems/1.9/gems/statemachine-2.1.0/lib/statemachine/action_invokation.rb:22:in `invoke_method'
	/Users/cremes/dev/mygit/rubinius/gems/1.9/gems/statemachine-2.1.0/lib/statemachine/action_invokation.rb:7:in `invoke_action'
	/Users/cremes/dev/mygit/rubinius/gems/1.9/gems/celluloid-0.13.0/lib/celluloid/calls.rb:11:in `dispatch'
```

Note that the error says, "ERROR -- : Statemachine::Statemachine crashed!"

That's not useful when there are several (dozens, hundreds) of statemachines in your project.


### Subclass Statemachine::Statemachine

```ruby

require 'statemachine'
require 'celluloid'

class VendingStateMachine < Statemachine::Statemachine
  include Celluloid
end


class VendingMachineContext

  def activate
    puts "activating"
  end

  def release(product)
    puts "releasing product: #{product}"
  end

  def refund
    puts "refunding dollar"
    raise "Can't refund the dollar."
  end

  def sales_mode
    puts "going into sales mode"
  end

  def operation_mode
    puts "going into operation mode"
  end

end

vending_machine = Statemachine.build(VendingStateMachine.new) do
  state :waiting do
    event :dollar, :paid, :activate
    event :selection, :waiting
    on_entry :sales_mode
    on_exit :operation_mode
  end
  trans :paid, :selection, :waiting, :release
  trans :paid, :dollar, :paid, :refund
  context VendingMachineContext.new
end

vending_machine.dollar
vending_machine.dollar
vending_machine.selection "Peanuts"
```

In this particular case you can create your own named Statemachine class (VendorStateMachine in this case). When there is a problem and the statemachine fails, the backtrace is less ambiguous about which particular state machine has broken.

```

going into sales mode
going into operation mode
activating
refunding dollar
E, [2013-01-20T10:36:51.922340 #26924] ERROR -- : VendingStateMachine crashed!
RuntimeError: Can't refund the dollar.
	/tmp/state2.rb:21:in `refund'
	kernel/common/method.rb:56:in `call'
	/Users/cremes/dev/mygit/rubinius/gems/1.9/gems/statemachine-2.1.0/lib/statemachine/action_invokation.rb:22:in `invoke_method'
	/Users/cremes/dev/mygit/rubinius/gems/1.9/gems/statemachine-2.1.0/lib/statemachine/action_invokation.rb:7:in `invoke_action'
	/Users/cremes/dev/mygit/rubinius/gems/1.9/gems/celluloid-0.13.0/lib/celluloid/calls.rb:11:in `dispatch'
```

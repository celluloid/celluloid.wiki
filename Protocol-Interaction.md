The asynchronous message protocol Celluloid uses can be used directly to add
new behavior to actors.

To send a raw asynchronous message to an actor, use [Celluloid::Mailbox#<<](http://celluloid.github.com/yard/Celluloid/Mailbox.html#%3C%3C-instance_method):

```ruby
actor.mailbox << MyMessage.new
```

Methods can wait on incoming MyMessage objects using the [Celluloid#receive](http://celluloid.github.com/yard/Celluloid.html#receive-instance_method) method:

```ruby
class MyActor
  include Celluloid

  def initialize
    async.wait_for_my_messages
  end

  def wait_for_my_messages
    loop do
      message = receive { |msg| msg.is_a? MyMessage }
      puts "Got a MyMessage: #{message.inspect}"
    end
  end
end
```

The #receive method takes a block, and yields any incoming messages which are
received by the current actor to the block, waiting for the block to return
true. Calls to #receive sleep until a message is received which makes the
block return true, at which point the matching message is returned.
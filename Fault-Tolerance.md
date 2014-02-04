Building fault-tolerant programs with Celluloid is a bit counterintuitive. This page attempts to explain the prerequisite building blocks you need to understand if you want to truly leverage Celluloid's approach to fault tolerance, then how you wire them together.

For starters, we suggest you acquaint yourself with [[Linking], [[Supervisors]], and [[Supervision Groups]]. These are the foundation of fault tolerant programs. However, these alone are only a part of Celluloid's fault tolerance story. This page will attempt to explain how you use these primitives to build fault tolerant programs, even if you're too lazy to click all those links and read the associated pages.

## Solving the DeadActorError Problem

Many Celluloid programs will start off looking something like this:

```ruby
class FooBar
  include Celluloid

  def initialize
    @baz_quux = Actor[:baz_quux]
  end

  def herp(burp)
    @baz_quux.derp burp
  end
end
```

However, there's a problem with this approach: `Actor[:baz_quux]` can crash. This means when we call `FooBar#herp`, there's a chance a `DeadActorError` can occur. Fixing these errors in a deterministic way seems hard! How can we write code that is free of race conditions and can prevent these `DeadActorErrors` from occurring?

The Celluloid answer: give up on determinism. Let's take a pessimistic view that any part of our program can crash at any time. We need a way to not only tolerate DeadActorErrors, but minimize the number of times they occur in practice. This is the "[Let It Crash](http://c2.com/cgi/wiki?LetItCrash)" philosophy espoused by Erlang.
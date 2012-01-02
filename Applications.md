Applications let you describe groups of actors you want to be supervised. This lets you start a group of actors in one fell swoop and also provides an additional level of supervision: applications supervise the supervisors of all the actors in your system, an approach knownas supervision trees.

Define Celluloid::Applications with the following syntax:

```ruby
class MyApplication < Celluloid::Application
  supervise MyActor, :as => :my_actor
  supervise AnotherActor, :as => :another_actor
end
```

This will start the MyActor and AnotherActor actors under a supervisor and automatically register them as Celluloid::Actor[:my_actor] and Celluloid::Actor[:another_actor].

To launch your application, do:

```ruby
MyApplication.run
```

This launches your application in the foreground. To launch in in the background, do:

```ruby
MyApplication.run!
```
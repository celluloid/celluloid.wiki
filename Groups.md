Groups let you describe groups of actors you want to be supervised. This lets you start a group of actors in one fell swoop and also provides an additional level of supervision: groups supervise the supervisors of all the actors in your system, an approach knownas supervision trees.

Define Celluloid::Groups with the following syntax:

```ruby
class MyGroup < Celluloid::Group
  supervise MyActor, :as => :my_actor
  supervise AnotherActor, :as => :another_actor
end
```

This will start the MyActor and AnotherActor actors under a supervisor and automatically register them as Celluloid::Actor[:my_actor] and Celluloid::Actor[:another_actor].

To launch your group, do:

```ruby
MyGroup.run
```

This launches your group in the foreground. To launch in in the background, do:

```ruby
MyGroup.run!
```
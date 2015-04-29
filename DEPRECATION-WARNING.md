### Backported Mode is the default, for a limited time.

If you're here, you've probably seen this warning in your logs and/or console:

```
WARN -- : +--------------------------------------------------+
WARN -- : |     Celluloid is running in BACKPORTED mode.     |
WARN -- : |   Time to update deprecated code, before v1.0!   |
WARN -- : +--------------------------------------------------+
WARN -- : |  Prepare! As of v0.17.5 you can begin updating.  |
WARN -- : +--------------------------------------------------+
WARN -- : |    Want to read about it? http://git.io/vfteb    |
WARN -- : +--------------------------------------------------+

```

#### You can make the warning go away.

You are encouraged to set use `require 'celluloid/current'` from now on, rather than `require 'celluloid'` or `require 'celluloid/autostart'`. This will expose as much out-of-date code as you can in your `Celluloid` implementations, as we approach `1.0` and start depreciating old syntax, conventions, and object behaviors.

The call for refactoring your code will officially start at version `0.17.5` but you can start experimenting now. Watch for updates and changelogs.

#### Step into the future of Celluloid.

That sounded cool. *The Future Is Now!* But it might end up being a lot of work depending on what you have going on. As of `0.17.0` it is possible to begin experiencing the way `Celluloid` will act and be, when `1.0` rolls around. Start bringing your code current now.

This brings you added performance, stability, and flexibility -- at the cost of refactoring sections that are depreciated either in syntax, behavior, or conventions.

As always, you are welcome to flag down someone on the `Celluloid` team to answer questions, or assist in refactoring code segments if you've hit a wall.

> This section will have specific guides on how to update your codebase.
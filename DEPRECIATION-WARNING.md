### Backported Mode is the default, for a limited time.

If you're here, you've probably seen this warning in your logs and/or console:

```
+-----------------------------------------------------------------------+
| Celluloid is running in BACKPORTED mode.                              |
| Update all depreciated code before 1.0!                               |
+-----------------------------------------------------------------------+
| See: https://github.com/celluloid/celluloid/wiki/DEPRECIATION-WARNING |
+-----------------------------------------------------------------------+
```

#### To make this go away:

You are encouraged to set `$CELLULOID_BACKPORTED = false` before you `require 'celluloid'` from now on, to expose as much broken code as possible, as we approach `1.0` and start depreciating old code, conventions, and object behaviors.

#### Step into the future of Celluloid.

That sounded cool, but it might end up being a lot of work depending on what you have going on. As of `0.17.0` it is possible to begin experiencing the way `Celluloid` will act and be, when `1.0` rolls around. Start now, in bringing your code current. This brings you added performance, stability, and flexibility -- at the cost of refactoring sections that are depreciated either in syntax, behavior, or convention.

> This section will have specific guides on how to update your codebase.
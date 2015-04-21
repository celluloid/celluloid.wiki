### Backported Mode is the default, for a limited time.

If you're here, you've probably seen this warning in your logs and/or console:

```
WARN -- : +-----------------------------------------------------------------------+
WARN -- : | Celluloid is running in BACKPORTED mode.                              |
WARN -- : | Clean any depreciated code before 1.0!                                |
WARN -- : +-----------------------------------------------------------------------+
WARN -- : | See: https://github.com/celluloid/celluloid/wiki/DEPRECIATION-WARNING |
WARN -- : +-----------------------------------------------------------------------+

```

You are encouraged to set `$CELLULOID_BACKPORTED = false` before you `require 'celluloid'` from now on, to expose as much broken code as possible, as we approach `1.0` and start depreciating old code, conventions, and object behaviors.

As of `0.17.0` it is possible to begin experiencing the way `Celluloid` will act and be, when `1.0` rolls around. Start now, in bringing your code current.

> This section will have specific guides on how to update your codebase.
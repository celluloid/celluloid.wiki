## 0.15: Last Pre-1.x Release

[[Overhaul Plan]]: a proposal for how to get to 1.0. 

### Features:
* Improved Supervisor system (more closely copied from Erlang/Akka, https://github.com/celluloid/celluloid/wiki/Overhaul-Plan)
* Generic timeouts with `timeout`
* Thread local emulation via `Celluloid::Thread`
* Multiplexing futures

### Bugs
* Shutdown is broken. Fix it!
* Recursion detection (for `#inspect`)
* signals based on `Conditions`

## 1.0: First stable release

### API FREEZE!
* Begin following semantic versioning

### Remove:
* Bang asynchronous syntax (with an option to pull it back in)

### Showstoppers
* Recursion detection [[#22](https://github.com/celluloid/celluloid/issues/22)]
* ~~Stale links [[#102](https://github.com/celluloid/celluloid/issues/102)]~~
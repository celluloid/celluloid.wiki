## 0.14: Last Pre-1.x Release

[[Overhaul Plan]]: a proposal for how to get to 1.0. 

### Major semantic changes:
* Run blocks in caller by default [[#55](https://github.com/celluloid/celluloid/pull/55)]

### Features:
* Improved Supervisor system (more closely copied from Erlang/Akka, https://github.com/celluloid/celluloid/wiki/Overhaul-Plan)
* Generic timeouts with `timeout`
* Thread local emulation via `Celluloid::Thread`
* Multiplexing futures

### Bugs
* Shutdown is broken. Fix it!
* Recursion detection (for `#inspect`)
* ~~Fix thread local access inside actors~~

### Deprecation warnings:
* ~~Bang asynchronous syntax~~
* ~~current_actor~~ (not deprecating)
* ~~has_mailbox~~ (gone)
* signals (to be replaced with `Conditions`)

## 1.0: First stable release

### API FREEZE!
* Begin following semantic versioning

### Remove:
* Bang asynchronous syntax (with an option to pull it back in)
* ~~current_actor~~ (wontfix)
* ~~has_mailbox~~ (gone in 0.13)

### Showstoppers
* Recursion detection [[#22](https://github.com/celluloid/celluloid/issues/22)]
* ~~Stale links [[#102](https://github.com/celluloid/celluloid/issues/102)]~~
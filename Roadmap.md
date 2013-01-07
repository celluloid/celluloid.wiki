## 0.13: Last Pre-1.x Release

### Deprecation warnings:
* Bang asynchronous syntax
* current_actor
* has_mailbox

### Major semantic changes:
* Run blocks in caller by default [[#104](https://github.com/celluloid/celluloid/pull/104)]

## 1.0: First stable release

### API FREEZE!
* Begin following semantic versioning

### Remove:
* Bang asynchronous syntax (with an option to pull it back in)
* current_actor
* has_mailbox

### Showstoppers
* Recursion detection [[#22](https://github.com/celluloid/celluloid/issues/22)]
* ~~Stale links [[#102](https://github.com/celluloid/celluloid/issues/102)]~~
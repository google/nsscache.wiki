# Bug Fixes

  * Logic error where cache\_map was used before it was defined in certain initialisation cases fixed and unit tested ([Issue #1](https://code.google.com/p/nsscache/issues/detail?id=#1))
  * 'verify' command now works correctly with non-'db' backends
  * Correct path to /etc/nsswitch.conf printed instead of None when performing system sanity checks during 'verify'.
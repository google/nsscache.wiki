This release contains performance improvements and memory allocation
improvements over 0.7.1 when dealing with large maps.  These fixes
were in 0.7.2 which was never released to the public website.

Additionally, some confusing but harmless verify warnings have been
fixed.

# Bug Fixes

  * verify command now recognizes when modules use libnss-cache and when they do not.
  * Add patch from Christian 'pingu' Marie that synchronises crypted userPassword in the shadow map if available.

## Bug Fixes from 0.7.2

  * slots used to reduce memory footprint for large maps.
  * Write() made destructive to reduce memory footprint for large maps.
  * MapEntry classes no longer use internal dict()s, to reduce memory waste.
  * Removed unecessary attribute validation in MapEntry classes for speed.
  * Removed unused methods from the Map API, e.g. Remove() and UpdateKey().
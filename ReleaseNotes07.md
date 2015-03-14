# Bug Fixes

  * The last-modify-timestamp is now updated correctly on incremental updates.

# New Features

  * `files` backend now has `netgroup` map support.
  * Incremental updates run faster when there are no updates.
  * `ldapsource` data source no longer pulls old data on incremental updates.
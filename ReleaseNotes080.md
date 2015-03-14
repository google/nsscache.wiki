This release includes support for automount map generation, as well as
some bugfixes.

The configuration option `files_timestamp_dir` has been renamed to `timestamp_dir`.

# Bug Fixes

  * Fix for sometime re-merge of incremental update data, now really does nothing if nothing need be done.
  * netgroup verify generates an info notice, not a warning, as it is unimplemented.
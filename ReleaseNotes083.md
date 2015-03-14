This release uses POSIX exit codes to report errors, no longer fails
to start if syslog's /dev/log is inaccessible, and includes some
speedups on netgroup creation.

# Bug Fixes

  * Does not crash if /dev/log is inaccessible.
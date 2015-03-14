This release fixes permissions issues with the nssdb backend, fixes Python 2.4 support, and makes the RPM build work.

Most patches submitted by Berend De Schouwer.  Thanks!

# Bug Fixes

  * Fix RPM builds.
  * Set index file permissions to match the permissions of main files.
  * Handle large output from makedb in the nssdb backend.
  * Uncomment a required field in example config.
  * Speed up length-finding of indices in Python 2.4.
  * Fix a race condition when rolling back nssdb files.
  * Fix unit tests on lock acquisition.
  * Include more files from revision control into the release tarball.
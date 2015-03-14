This release fixes several bugs with the (experimental) zsync
source; fixes handling of some exception types and GPG errors, fixes a regression with force-write.

# New Features

  * zsync failures and gpg decryption errors now terminate an update, rather than falling back to a HTTP fetch.
  * Local timestamps more than 1 hour in the future are ignored.
  * --verbosity in the test runner shows more information.

# Bug Fixes

  * Handles missing and multiple signatures from pyme without crashing.
  * InvalidMap raised if zsync decompress fails.
  * InvalidMap now caught in the commmand object.
  * Package dependencies on pycurl and python-ldap fixed.
  * Behaviour of --force-write flag regression now fixed.
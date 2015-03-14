_From: [MotivationBehindNssCache](MotivationBehindNssCache.md)._


# NSS Cache

![http://nsscache.googlecode.com/nsscache.png](http://nsscache.googlecode.com/nsscache.png)

`nsscache` is an abstraction expecting some **data source**, containing a map of etries, and a target **data cache** to write to.

As a data source, it supports:

  * LDAP

It should be easy to add support for alternate methods, e.g. HTTPS/XML, SQL, a file share over NFS or CIFS, rsync, and so on.

The NSS maps it supports are:

  * `passwd`
  * `group`
  * `shadow`
  * `netgroup`
  * `automount`

The cache targets supported include:

  * Berkeley DB as used by `libnss_db.so`
  * Plain text in the format expected by `libnss_files.so`

It should be easy to add support for SQLite or tcdb databases, too.


`nsscache` gives you a simple configuration file defining:

  * data sources
  * maps to update
  * destination paths
  * options for connecting to, say, ldap servers, query filters, etc

It supports locking, to prevent multiple instances from corrupting each other.

Lots of syslogging to let you know what's going on.

Debug tools for helpdeskers and sysadmins and users to see the current state and validity of the database.

Hooks for monitoring the freshness of the databases, to ensure you're meeting your SLA.

All the stuff you expect from a tool written by sysadmins for sysadmins.

## Recap

`nsscache` keeps a full local copy, no network in the NSS codepath.

Local copies are as fast as reading a local disk, and as reliable; are persistent across reboot.


Cron allows a tunable update time, nsscache lets you decide the method to perform the update.

Incremental updates are a huge win -- they are tiny and drastically reduce bandwidth (more than 95% observed reduction) and load on directory service.  50m weekly queries become ~500k.

You can then reduce the amount of supporting infrastructure.

`nsscache` is easy to deploy -- you can drop this on a single host, roll it out to one thousand, whatever you want.


See our [TODO](TODO.md) list for other planned features.

There's some [AlternateSolutions](AlternateSolutions.md) that would also satisfy our requirements, and some non-solutions with an explanation of why we didn't think they were suitable.

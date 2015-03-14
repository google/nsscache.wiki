## Fix all existing bugs

Fix all the stack smashes, memory leaks, threading and locking bugs in nscd, nss\_ldap, and glibc in this NSS codepath.  Try to get the patches accepted upstream.

This still doesn't address the root issue -- that the network is unreliable and NSS doesn't tolerate anything less than 100% reliability.

Djikstra once said (paraphrased) that "debugging takes twice the effort of programming," and we're not software engineers, so what hope do we have? ;-)

## Fix POSIX

We'd like to write an RFC someday; add EAGAIN to the syscalls, add a getgroupsbyuid() or add getgroups() from GNU libc to POSIX, and so on.  Basically we'd prefer to come up with a better API, implement it first, and convince people it's a good idea, before trying to standardise it.

## Write a new `nscd`

One exists already, it's pretty awesome; it doesn't load the shared libraries into its own address space, it's single threaded, and it's small and easy to understand: [unscd](http://busybox.net/~vda/unscd/).  jaq has some deb packages he might share if you're nice.

But again, this doesn't fix the root issue, there are still cases where you will get network errors before the data is cached.

## Write another `nss_ldap`

We believe there's a rewrite of `libnss_ldap.so` too, a more complex NSS library that does local stateful full caching in RAM.

This sounds like our solution, but more complicated.

## Use a different directory service

AD is only useful if you have only Windows clients.

Still has the network and lots of code between the user and the directory service

## Move the directory to the workstation

Sun's NIS did this with `ypslave` ;-)

A local OpenLDAP daemon?

OpenLDAP is a large complex daemon for a workstation to be running -- you have better things to use your memory for.  It also doesn't prevent bugs in the NSS codepath, and increases the number of `slapd` instances you need to maintain.

Thinking abstractly, though, this is exactly what `nsscache` does.

## Expensive commercial answers

Sure.

## `nss-updatedb` + `nss_db`

`nss-updatedb`, packaged with `libnss_db.so`, is a C program, hard to read, no flexibility in configuration.

So if you use it, and it works, don't fix what ain't broke.

We <3 Python, though.

## SQLite or tcdb backend

Sounds good but we haven't found a performance issue yet to require something like that.  Feel free to write it though, good patches gladly accepted.

See also the [TODO](TODO.md) list.
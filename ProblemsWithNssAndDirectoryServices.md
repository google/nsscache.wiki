_From [the motivation](MotivationBehindNssCache.md) behind writing the `nsscache` tool._

_Previous: [a background and introduction to the Name Service Switch](BackgroundOnNameServiceSwitch.md)._

# NSS never fails

Recall that there is no EAGAIN for NSS functions, so we have no way to indicate to the user that there's a temporary failure with the database.

This is the most important point on this page, so let it sink in :-)  Everything else on this page is a discussion of how networks fail and are unreliable.

Let's detour a bit and investigate what happens to NSS when there are reliability and speed problems.

## Failure Impact

When NSS calls fail due to errors in transmission, there is no way to indicate to the user that there was an error; the only responses available are "that thing doesn't exist" and "here is the thing you asked for".

So a transient error between `libnss_ldap.so` on the client and the directory service on a remote host can manifest itself as transient and unexpected behaviour visible to the user, such as in the following:

  * failed logins -- you are not there so pam\_unix or something else denies you
  * access to files
    * locally on failed (empty) or partial initgroups() causing you to not be in the correct groups
    * remotely when a file server fails group lookups
  * apache can't find you or a group (like basic auth) so denies access
  * can't launch cgi-bin (apache won't run executables for people that don't exist)
  * can't find UserDir (http://foo/~you/)
  * any application that controls access via user existance or group data (j2ee custom apps, perl/python cgis, php, etc)
  * sendmail refusing to receive mail -- you don't exist, so can't receive mail for you, and returns a 5xx permanent failure, instead of, say, a 4xx temporary failure
  * can't run cronjob (won't execute if you don't exist)
  * script behaviour: failed `ps -ef`, `cd ~bob`

A slow response can create other failure modes, that are indistinguishable from hard errors -- rather than fail quickly, the user will notice significant delays in response time.

  * run commands like we just talked about and hanging
  * sitting at console, hanging at a login prompt -- sometimes only to fail.  This also affects `root`, though `libnss_ldap.co` has an undocumented config option (in `/etc/nss_ldap.conf`) `nss_initgroups_ignoreusers` to mitigate this.
  * also impacts automated jobs, services; if a job takes longer to run, say an rsync that stats some files, running every 5 minutes, and this job now takes 6 minutes to run, the effect is that more and more identical jobs will be launched, which increases the system load, and reduces the capacity of the machine to provide service.

Slowness is intermittent, too -- transient problems are annoying and hard to debug.

What specifically causes these failures and slowdowns?  Two areas; those generally applicable to any network service, and those specific to the GNU libc NSS design and implementation.

### General Causes of failure

**Inevitability of failure**

  * network will go down, service will go down
  * in large controlled LANs this can be mitigated with expensive redundancies

  * costly to do in dozens of locations or more
  * crazy redundancy not an option for small installations/institutions
  * can't fail makes maintenance, upgrades harder (have to avoid service ever going down)

  * even with redundancy, lots of failure modes possible

  * unexpected packet loss (loose line card/optics), local network floods, routing loops/bad routes, router software bugs,

  * server software failures, load balancer hardware or software failures
  * many possible failure points in any network service

  * and yet NSS still expects **NO** failure
  * finally -- who wants to have a service with an effective mandate of 100% uptime?  why make more DNSs -- and even dns is better designed for failure

  * those are general cases for failure, what about performance issues?


# Performance Impact

**even tiny interactive slowdowns have large impact on user**

  * paper by miller, cited below,
  * 0.1 second is about the limit for having the user feel that the system is reacting instantaneously
    * we expect ls -l and many others to be "instantaneous"

  * around 1 second is when the flow of thought of a user gets interrupted
  * just like mitigating failures, avoiding slowdowns is expensive, too...

# 299123456789101112m/s

**with many sites you have to either transit a WAN link or start having a local service footprint at every site** with many locations, you probably want to minimize local infrastructure everywhere
  * footprint everywhere increases cost of maintenance, increases the number of moving/critical parts in the system, introduces replication of directory as a new problem, and much much more
  * the less stuff you manage, the happier you are

  * conversely, the more you can go upstream for your service, the better
  * BUT on a WAN...

  * speed of light introduces physcially unavoidable latencies
  * real-world fact is that not all service providers are created equal -- packet loss and/or clogged links are often unavoidable
  * can't choose ISPs, can't place datacenters

  * packet loss particularly bad for short tcp connections:  3 second retransmit on initial syn or syn/ack
    * a short ldap query is ~30 packets, so 1% packet loss translates to a dropped syn or syn/ack about every 6 connections and a 3 second hang
  * you are torn between a lot of critical services spread all over the place, or relying on WAN traffic

  * we're not just talking about a little WAN traffic



# Lots of network traffic!

**For example -- 10,000 users with 10,000 hosts and 1,000 groups -- largest group at 10,000 members.
  * ~6 megs on the wire for full retrieval of 10,000 member passwd map (getent loop, ls -l /home, cd ~«TAB»)
  * ~1 meg on the wire for a single group of 10k members -- more like ~3 megs for all 1,000 groups
    * 1 meg on a WAN is not "instantaneous" and gets worse as that goes to 2, 5, 10, or 50 megs
      * even on a LAN this can bite you**

  * you feel it interactively -- more than .1 second that's for sure
  * doesn't just happen every once and a while...


# Volume of queries

**we've observed that the average host does about 7000 nss\_ldap queries per day
  ***many**factors can vary this, and you can get a wide range across hosts & behaviours**

  * 1,000 hosts generate ~7M queries per day
    * potentially many thousands of hosts

  * this traffic is spiky -- user behaviour, automated job behaviour
  * peak traffic hours exist and can compound issue on both network and service
    * compete with other peak traffic (e.g. WAN worse during the day)
    * require extra capacity to compensate
    * time-sensitive traffic -- remember impact on users

  * to highlight:  in a small, controlled LAN with well-groomed software you typically don't run into all this pain

  * it's the variety of sites and a far-reaching WAN that gets you
  * linux meets enterprise!

  * regardless, even without a WAN you still have a critical service to worry about...

  * beyond general cases we've talked about so far, there are specific implementation issues (and bugs) that cause extra network traffic


# Implementation Specific Issues

**Specific Causes: Unecessary Network Chatter
  * full map lookups are done via get\*ent loops -- each time you call getent for a map, you return the next entry in the map until you've returned them all
    * is a common gnu/libc semantic and defined behaviour in the posix API
    * fortunately, good implementations don't turn 10k getent calls into 10k ldap queries
      * still have to dump all N-megabytes over the WAN
      * nss\_ldap appears to do this asyncronously -- you'll start to dump the whole thing on a single getent call**

  * worse, these get\*ent loops are difficult to cache in current software

  * nscd is hit/miss cache, doesn't know full database contents so can't return "next"

  * has to call out to nss\_ldap or other library everytime, means hitting network on each of these calls

  * for example, initgroups() on login needs to loop over the group map to get all your supplementary groups

  * recent gnu/libc improvements allow for nscd to cache this call
  * caches are still caches
    * contents time out

  * TTLs typically fairly short (5 minutes)
  * cache could restart or worse.. crash
  * speaking of crashing...


# Specific Causes: Unreliable Software


**nscd particularly frustrating**

  * heavily threaded
    * lots of threading -- threads mean race conditions, more subtle class of timing bugs

  * tries to "optimize" at expensive of clean/readable code
    * silly, exists for network

  * N threads on a busy system not always enough (blocking)

  * nscd dynamically loads the nss\_modules.so into its address space
    * bugs in modules can cause nscd itself to crash or leak
      * for example, a recently patched file descriptor leak in nss\_ldap caused nscd itself to leak fds over time
      * nscd has a small stack size, doesn't mix well with large data sets being handled on the stack, leads to stack smashes (we've seen two at least)

  * in fact, we've found many memory leaks, stack smashes, buffer overruns, deadlocks in normal operation of nscd
  * means you need a babysitter watching nscd to make sure it hasn't crashed or hung
  * can run without nscd, at expense of increased dependance on network response + traffic

  * now we're done complaining, I mean isolating the issues and root causes, how do we go about fixing it?

_Next: [Requirements for a solution to these problems](RequirementsForASolution.md)._
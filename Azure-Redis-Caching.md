Redis Caching
* Caching Overview
* What is Redis Cache
* Creating a Redis Cache
* Developing Redis Cache Client
* Controlling Expiration

## Caching Overview

Caching is a mechanism for
* Storing data close to where it is used (application) than the original source (database).
* A mechanism used to speed up the system.
* A mechanism for decreasing load on a system component.

Caching is most effective when a client instance repeatedly reads the same data, especially if all the following
conditions apply to the original data store:

It remains relatively static.
* It's slow compared to the cache’s speed.
* It's subject to a significant level of contention.
* It's far away when network latency can cause access to be slow.

**When you consider Caching!**
* Application should be able to withstand cached data unavailability.
* Do not store important information only in the cache.
* Balance the number of the objects versus the size of the objects.
* Use the minimal but complete set of key for caching.




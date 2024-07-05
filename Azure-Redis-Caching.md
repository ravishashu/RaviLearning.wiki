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
**Strategies when caching data:** 

- **Using a private cache**, where data is held locally on the computer that's running an instance of an application or service. 
- **Using a shared cache**, serving as a common source which multiple processes and/or machines can access. 

The process that provides the user interface for a system, such as a web browser or desktop application, performs client-side caching, while the process **client-side and the server-side** that provides the business services that are running remotely performs the server-side caching. 

**Private caching:** The most basic type of cache is an in-memory store. It's held in the address space of a single process and accessed directly by the code that runs in that process. This type of cache is very quick to access. It can ![](Aspose.Words.ba7e5da4-fa25-46af-8794-33fef531aca4.003.png)also provide an extremely effective means for storing modest amounts of static data, since the size of a cache is typically constrained by the volume of memory that's available on the machine hosting the process. 

If you need to cache more information than is physically possible in memory, you can write cached data to the local file system. This will be slower to access than data that's held in-memory but should still be faster and more dependable than retrieving data across a network. If you have multiple instances of an application that uses this model running concurrently, each application instance has its own independent cache holding its own copy of the data. 

Think of a cache as a snapshot of the original data at a point in the past. If this data is not static, it is likely that different application instances hold different versions of the data in their caches. Therefore, the same query performed by these instances can return different results. 


![img](https://github.com/ravishashu/Domain-Driven-Design/blob/master/Images/Aspose.Words.ba7e5da4-fa25-46af-8794-33fef531aca4.004.jpeg)

![](Aspose.Words.ba7e5da4-fa25-46af-8794-33fef531aca4.004.jpeg)

**Shared caching:** Using a shared cache can help alleviate concerns that data might differ in each cache, which can occur with in-memory caching. Shared caching ensures that different application instances see the same view of cached data. It does this by locating the cache in a separate location, typically hosted as part of a separate service. 

![](https://github.com/ravishashu/Domain-Driven-Design/blob/master/Images/Aspose.Words.ba7e5da4-fa25-46af-8794-33fef531aca4.005.jpeg)


### Pinning Entries

A pinned entry is one that cannot be removed by an eviction policy. This is useful when the entry is a stateful resource, like a lock, that can only be discarded after the client has finished using it. In those cases the behavior of evicting an entry and recomputing it would cause a resource leak.

An entry can be excluded from maximum size eviction by using weights and evaluating the entry to a weight of zero. The entry then does not count towards the overall capacity and is skipped by the maximum size eviction. A custom `Weigher` must be defined that can evaluate if the entry is pinned.

An entry can be excluded from expiration by using a duration of `Long.MAX_VALUE`, or roughly 300 years. A custom `Expiry` must be defined that can evaluate if the entry is pinned.

The weight and expiration are evaluated when the entry is written into the cache. This can be accomplished using `cache.asMap().compute` to pin and unpin the entry.

### Recursive Computations

A load, computation, or callbacks performed inside of an atomic operation may not write into the cache. These recursive writes are [not allowed][recursive-update] by `ConcurrentHashMap` and may result in a livelock (Java 8) or an `IllegalStateException` (Java 9).

A workaround is to perform the computation asynchronously, such as by using `AsyncLoadingCache`. In this scenario the mapping has been established, the value is a `CompletableFuture`, and the computation is performed outside of the cache's atomic scope. This may still deadlock if an unordered dependency chain occurs or if the executor exhausts its thread pool. To minimize this scenario, a [Executors.newCachedThreadPool()][cached-executor] should be set on `Caffeine.executor`.

[recursive-update]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.html#compute-K-java.util.function.BiFunction-
[cached-executor]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Executors.html#newCachedThreadPool--

### Write Contention

A case where Caffeine may suffer from contention is when the number of entries currently being computed is similar to or greater than the maximum number of entries that the cache has ever contained. This corresponds to the currently computing entries being close to the total capacity of the underlying `ConcurrentHashMap`, which blocks resizing the map until the loading functions complete.

This is expected to happen while the cache is warming up (although likely not at all). It may be more prevalent in small caches, where the number of ongoing computations is similar to the cache's capacity. If you are observing contention due to an issue like this (manifesting as threads making different requests blocking on the same lock in `ConcurrentHashMap`), consider increasing the initial capacity to your expected maximum concurrency to compensate, or use an async cache.

A good rule of thumb is described in `ConcurrentHashMap's` internal documentation,
> Lock contention probability for two threads accessing distinct elements is roughly
1 / (8 * # of elements) under random hashes.
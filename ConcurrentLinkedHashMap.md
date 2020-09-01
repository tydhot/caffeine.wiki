#### Computing

[ConcurrentLinkedHashMap][1] inherits the non-atomic `ConcurrentMap` default methods (`compute`, `computeIfAbsent`, `computeIfPresent`, and `merge`). Caffeine implements atomic versions of these Java 8 additions.

#### Weigher

ConcurrentLinkedHashMap requires a minimum weight of 1. Like Guava, Caffeine allows a minimum weight of 0 to indicate that the entry will not be evicted due to a size-based policy.

#### Asynchronous notifications

ConcurrentLinkedHashMap processes eviction notifications from a queue that any calling thread may take from. Caffeine delegates to the configured executor (default: [ForkJoinPool.commonPool()][2]).

#### Snapshot views

ConcurrentLinkedHashMap supports snapshot views in retention order. Caffeine provides this functionality in `Policy.Eviction`, obtained through `Cache.policy()`, where `ascendingMapWithLimit` is `coldest` and `descendingMapWithLimit` is `hottest`.

#### Serialization

ConcurrentLinkedHashMap retains the entries and discards the eviction order when serializing. Caffeine, like Guava, retains only the configuration and no data.

[1]: https://code.google.com/p/concurrentlinkedhashmap
[2]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ForkJoinPool.html
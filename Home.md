Caffeine is a [high performance](Benchmarks) Java 8 based caching library providing a [near optimal][efficiency] hit rate.

A Cache is similar to [ConcurrentMap][concurrent-map], but not quite the same. The most fundamental difference is that a [ConcurrentMap][concurrent-map] persists all elements that are added to it until they are explicitly removed. A `Cache` on the other hand is generally configured to evict entries automatically, in order to constrain its memory footprint. In some cases a `LoadingCache` or `AsyncLoadingCache` can be useful even if it doesn't evict entries, due to its automatic cache loading.

Caffeine provide flexible construction to create a cache with a combination of the following features:
 * [automatic loading of entries][population] into the cache, optionally asynchronously
 * [size-based eviction][size] when a maximum is exceeded based on [frequency and recency][efficiency]
 * [time-based expiration][time] of entries, measured since last access or last write
 * [asynchronously refresh][refresh] when the first stale request for an entry occurs
 * keys automatically wrapped in [weak references][reference]
 * values automatically wrapped in [weak or soft references][reference]
 * [notification][listener] of evicted (or otherwise removed) entries
 * [writes propagated][writer] to an external resource
 * accumulation of cache access [statistics][statistics]

To improve integration, [JSR-107 JCache](JCache) and [Guava](Guava) adapters are provided in extension modules. JSR-107 standardizes a Java 6 based API to minimize vendor specific code at the cost of features and performance. Guava's Cache is the predecessor library and the adapters provide a simple migration strategy.

Contributions are welcome. Please read the [design document][design-doc], [developer setup guide][contribute], and [roadmap](https://github.com/ben-manes/caffeine/wiki/Roadmap).

[guava]: https://github.com/google/guava
[clhm]: https://code.google.com/p/concurrentlinkedhashmap
[guava-cache]: https://code.google.com/p/guava-libraries/wiki/CachesExplained
[concurrent-map]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentMap.html
[population]: https://github.com/ben-manes/caffeine/wiki/Population
[size]: https://github.com/ben-manes/caffeine/wiki/Eviction#size-based
[efficiency]: https://github.com/ben-manes/caffeine/wiki/Efficiency
[time]: https://github.com/ben-manes/caffeine/wiki/Eviction#time-based
[refresh]: https://github.com/ben-manes/caffeine/wiki/Refresh
[reference]: https://github.com/ben-manes/caffeine/wiki/Eviction#reference-based
[listener]: https://github.com/ben-manes/caffeine/wiki/Removal
[writer]: https://github.com/ben-manes/caffeine/wiki/Writer
[statistics]: https://github.com/ben-manes/caffeine/wiki/Statistics
[design-doc]: https://github.com/ben-manes/caffeine/wiki/Design
[contribute]: https://github.com/ben-manes/caffeine/wiki/Contribute
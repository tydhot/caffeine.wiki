Terminology:
* **eviction** means removal due to the policy
* **invalidation** means manual removal by the caller
* **removal** occurs as a consequence of invalidation or eviction

### Explicit Removals
At any time, you may explicitly invalidate cache entries rather than waiting for entries to be evicted.

```java
// individual key
cache.invalidate(key)
// bulk keys
cache.invalidateAll(keys)
// all keys
cache.invalidateAll()
```

### Removal Listeners
```java
Cache<Key, Graph> graphs = Caffeine.newBuilder()
    .removalListener((Key key, Graph graph, RemovalCause cause) ->
        System.out.printf("Key %s was removed (%s)%n", key, cause))
    .build();
```

You may specify a removal listener for your cache to perform some operation when an entry is removed, via `Caffeine.removalListener(RemovalListener)`. The `RemovalListener` gets passed the key, value, and `RemovalCause`. 

Removal listener operations are executed asynchronously using an [Executor][2]. The default executor is [ForkJoinPool.commonPool()][3] and can be overridden via `Caffeine.executor(Executor)`. When the operation must be performed synchronously with the removal, use [CacheWriter](Writer) instead.

Note that any exceptions thrown by the `RemovalListener` are logged (using [Logger][1]) and swallowed.

[1]: http://docs.oracle.com/javase/8/docs/api/java/util/logging/package-summary.html
[2]: http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Executor.html
[3]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ForkJoinPool.html
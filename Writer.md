```java
LoadingCache<Key, Graph> graphs = Caffeine.newBuilder()
  .writer(new CacheWriter<Key, Graph>() {
    @Override public void write(Key key, Graph graph) {
      // write to storage or secondary cache
    }
    @Override public void delete(Key key, Graph graph, RemovalCause cause) {
      // delete from storage or secondary cache
    }
  })
  .build(key -> createExpensiveGraph(key));
```

`CacheWriter` allows the cache to act as a facade to the underlying resource and, when combined with a `CacheLoader`, all reads and writes can propagate through the cache. Writers expand the atomic operation on the cache to include synchronizing with an external resource. This means that the cache will block subsequent mutative operations for the entry and reads will return the previous value until the write completes. If the writer fails then the mapping is left unchanged and the exception propagates to the caller.

The `CacheWriter` is notified when an entry is created, mutated, or removed. A mapping that is loaded (e.g. `LoadingCache.get`), reloaded (e.g. `LoadingCache.refresh`), or computed (e.g. `Map.computeIfPresent`) is not communicated.

Note that the `CacheWriter` may not be used in conjunction with `weak keys` or `AsyncLoadingCache`.

### Possible Use-Cases
`CacheWriter` is an extension point for complex workflows that require an external resource to observe the sequential order of changes for a given key. These usages are supported by Caffeine, but not natively built-in.

#### Write Modes

A `CacheWriter` may be used to implement a write-through or write-back cache.

In a *write-through cache* the operations are performed synchronously and the cache will only be updated if the writer completes successfully. This avoids race conditions where the resource and cache are updated as independent atomic operations.

In a *write-back cache* the operation to the external resource is performed asynchronously after the cache has been updated. This improves write throughput at the risk of data inconsistency, such as leaving invalid state in the cache if the write fails. This approach may be useful to delay writes until a specific time, limit the write rate, or batch write operations.

A write-back extension might implement some or all of the following features:
- Batching and coalescing the operations
- Delaying the operations until a time window
- Performing a batch prior to a periodic flush if it exceeds a threshold size
- Loading from the write-behind buffer if the operations have not yet been flushed
- Handling retrials, rate limiting, and concurrency depending on the the characteristics of the external resource

See [write-behind-rxjava][write-behind-rxjava] for a simple example using [RxJava][rxjava].

#### Layering

A `CacheWriter` may be used to integrate multiple caching layers.

A *layered cache* loads from and writes to an external cache that is backed by the system of record. This allows having a small fast cache that falls back to slow large cache. Typical tiers are off-heap, file-based, and remote caches.

A *victim cache* is a layering variant where the evicted entries are written to the secondary cache. The `delete(K, V, RemovalCause)` allows for inspecting why the entry was removed and reacting accordingly.

#### Synchronous Listeners

A `CacheWriter` may be used to publish to synchronous listeners.

A *synchronous listener* receives event notifications in the order that the operations occur on the cache for a given key. The listener may either block the cache operation or queue the event to be performed asynchronously. This type of listener is most often used for replication or constructing a distributed cache.

[rxjava]: https://github.com/ReactiveX/RxJava
[write-behind-rxjava]: https://github.com/ben-manes/caffeine/tree/master/examples/write-behind-rxjava
A lock-free stack that employs an elimination and combining backoff arena to reduce contention. Elimination cancels opposite operations (pushes and pops) while combinining batches similar operations (pushes). Both techniques reduce the contention on the top of the stack and together offer high performance in symmetric and asymmetric workloads. The benefit of using an arena is demonstrated by adapting this [benchmark][1] where the backoff strategy was manually disabled.

This class is marked as [@Beta](https://github.com/ben-manes/caffeine/blob/master/caffeine/src/main/java/com/github/benmanes/caffeine/Beta.java).

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/throughput/concurrent_linked_stack.png | height = 400px ]]

[1]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/ConcurrentQueueBenchmark.java
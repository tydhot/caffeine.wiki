A lock-free queue that supports concurrent producers and is restricted to a single consumer. This implementation employs a combining backoff arena to reduce contention caused by multiple producers. The benefit of using an arena is demonstrated by adapting this [benchmark][1] where the backoff strategy was manually disabled.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/throughput/single_consumer_queue.png | height = 400px ]]

[1]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/SingleConsumerQueueBenchmark.java
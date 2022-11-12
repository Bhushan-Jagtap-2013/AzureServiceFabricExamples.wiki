Collections [Single Threaded] -> Concurrent collections [multi-Threaded] -> Reliable collections [multi node]
Reliable collections
- Persisted by local disk and survives power outages
- Replicated to + 2 nodes. Services node failures
- Asynchronous - not blocking and scales
- Transaction support

# Types
- Reliable dictionary
- Reliable queue
- Reliable concurrent queue. Optimized reliable queue.

# Transactions
- For reliable dictionary write operation in transaction take lock on single row / value. Read do not take log.
- For reliable queue, entire queue is locked while transaction is in process.
- For reliable concurrent queue, allows multiple transactions in queue but do not maintain order of elements.

Recommendations
- Keep transaction short and close asap.
- Prefer granular dictionaries.
- Handle timeouts while working with storage.

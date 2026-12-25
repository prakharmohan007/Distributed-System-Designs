# Distributed Cache

## 1. Problem Statement

You are in a system design interview, and the interviewer says:

> *"We run a large online store. Every product page reads from the database, and on busy days the database cannot keep up. Pages slow down, and some fail to load. We want to put a cache in front of it. How would you design one?"*

You ask how big the problem is, and they add:

> *"At peak, about 1 million reads per second. The data people read most is around 2 TB, so it will not fit in one machine's memory."*

So the task is to design a distributed in-memory key-value cache that sits between the application servers and the database. It should serve hot data in about a millisecond, take read load off the database, and grow by adding machines.

The cache is **not the source of truth**. Losing an entry costs a database read, not data. Most decisions below follow from that.

## 2. Information Gathering

We are building the cache service itself, not choosing or configuring an existing one such as Redis or Memcached. The goal here is to ask the questions whose answers change the design.

<details>
<summary><strong>Question 1: How much data needs to stay in the cache?</strong></summary>

> **Decides:** whether we need sharding.

Ask for the number of hot items and their average size. Multiplied together, they give the memory we need.

- **It fits on one machine:** no partitioning is needed. One primary with a replica for availability is enough, as long as one machine can also handle the traffic.
- **It does not fit on one machine:** we have to split the data across shards. That brings in consistent hashing, request routing, and a service that tracks which shard owns what.

</details>

<details>
<summary><strong>Question 2: How large are individual values?</strong></summary>

> **Decides:** the value size limit, and whether large values belong in the cache at all.

Ask for both the average and the maximum, because a few very large values can cause trouble even when the average is small.

- **Small values (bytes to a few KB):** memory or request rate is usually the limit. Per-entry metadata also matters, since for tiny values it can take more space than the value.
- **Large values (hundreds of KB or more):** the network can become the limit before memory does. We would set a size cap, compress or split values, or keep them in object storage and cache only a reference.

</details>

<details>
<summary><strong>Question 3: What is the peak request rate, and is it spread evenly across keys?</strong></summary>

> **Decides:** how we scale reads (shards, replicas, or a local cache) and how we handle hot keys.

These belong together, because total traffic and traffic per key are solved differently.

- **High traffic, spread evenly:** add shards or read replicas.
- **High traffic on a few keys:** adding shards does not help, because each hot key still lives on one shard. We need copies of the hot keys, or a small cache inside the application servers.
- **Sudden spikes:** we also need protection against many requests missing on the same key at once.

</details>

<details>
<summary><strong>Question 4: What is the ratio of reads to writes?</strong></summary>

> **Decides:** whether replicas can share the load, and whether caching is worth it.

- **Mostly reads:** the best case for a cache. Replicas can also share the read load.
- **Many writes:** entries are often invalidated before they are read again, so the hit ratio drops. Replicas do not add write capacity, since every write must reach all of them. We would add shards, and question whether this data should be cached at all.

</details>

<details>
<summary><strong>Question 5: How stale can the data be?</strong></summary>

> **Decides:** the replication mode, the TTL, and how we invalidate data.

- **Seconds or minutes are fine:** use asynchronous replication, a TTL, and invalidation on write. This is the simplest and fastest design.
- **Users must see their own writes:** invalidate or update the cache before confirming the write, and send those reads to the primary, because a replica may be behind.
- **No staleness allowed:** the cache must coordinate every write with its replicas and the database, which adds latency and reduces availability. It is often better to read that data directly from the database.

</details>

<details>
<summary><strong>Question 6: Can we afford to lose cached data?</strong></summary>

> **Decides:** the write policy (write-around or write-back) and how durable writes must be.

In other words, are we building a cache or a data store?

- **Yes, it can be rebuilt from the database:** keep everything in memory and replicate asynchronously. Replicas exist to protect the database from a flood of misses, not to protect the data.
- **No, the cache holds the only copy for some time:** this happens when writes go to the cache first and reach the database later. We need a durable log or synchronous replication before confirming a write.

</details>

<details>
<summary><strong>Question 7: What happens if the cache is unavailable?</strong></summary>

> **Decides:** whether we need replicas and automatic failover.

Ask whether the database can handle the full traffic without the cache.

- **It can:** a cache failure only makes things slower. Simple failover is enough, and we might even run without replicas to save memory.
- **It cannot:** the cache is now critical to the whole system. We need replicas in different availability zones, automatic failover, and limits on how many requests may reach the database during a failure.

</details>

<details>
<summary><strong>Question 8: What latency do we need?</strong></summary>

> **Decides:** where the cache runs (separate service or in-process) and how requests are routed.

- **About a millisecond:** a dedicated cache cluster works. Clients should contact the right shard directly, because a proxy adds another network hop.
- **Microseconds or less:** a network call is usually too slow. We need a cache inside the application process, which uses more memory and is harder to invalidate.
- **Several milliseconds are fine:** a proxy becomes a good option, since it keeps the clients simple.

</details>

<details>
<summary><strong>Question 9: How is the data accessed over time?</strong></summary>

> **Decides:** the eviction policy.

- **Recently used items are likely to be used again** (sessions, feeds): evict the least recently used (LRU).
- **The same items stay popular for a long time** (product catalogs): evict the least frequently used (LFU).
- **Large scans or crawlers read many items once:** plain LRU would push out the hot data, so we need a policy that resists scans.
- **Data is only valid for a fixed time** (one-time codes): rely mainly on TTL.

</details>

<details>
<summary><strong>Question 10: Which operations must the cache support?</strong></summary>

> **Decides:** the API, the data structures, and how we handle concurrency inside a node.

- **Only get, set, and delete on opaque values:** the storage engine stays simple.
- **Counters, lists, or conditional updates:** each operation must be atomic on the server. This affects how we handle concurrency inside a node.
- **Operations across several keys:** related keys should live on the same shard, which affects how we partition the data.

</details>

<details>
<summary><strong>Question 11: Who will use it, and from where?</strong></summary>

> **Decides:** isolation between teams, and whether we need a cluster per region.

- **One application:** a single cluster with simple limits is enough.
- **Many teams:** we need separate namespaces, memory quotas, and rate limits, so that one team cannot evict another team's data.
- **Several regions:** each region needs its own cluster to keep latency low, and invalidations must reach every region.

</details>

### If time is short

Ask about **data size, traffic, staleness, and data loss** first. These usually have the biggest effect on the design. End by repeating the answers back to the interviewer, so that you both agree on what you are building.

## 3. Requirements

These are the outcome of information gathering. This walkthrough assumes the following answers: the hot data does not fit on one machine, the database cannot handle the full traffic alone, data may be a few seconds old, and cached data can be lost.

### Functional

- `get` a value by key.
- `set` a value with a time to live (TTL).
- `delete` a key, so applications can invalidate it.
- Evict entries automatically when memory is full.

### Non-Functional

- **Latency:** about a millisecond within the region.
- **Scalability:** adding nodes increases both memory and throughput, and moves few keys.
- **Availability:** one node failure must not take down the cache or flood the database.
- **Consistency:** eventual, with staleness bounded by TTL.
- **Cost:** RAM is expensive, so avoid storing unnecessary copies.

### Out of Scope

- Durable storage, range queries, and transactions across keys.
- Multi-region replication.
- Authentication and tenant quotas.

## 4. API and Data Model

```text
get(key)                              -> value | miss
set(key, value, ttl, version?)        -> ok | rejected
delete(key, version?)                 -> ok
```

Each entry holds:

| Field | Purpose |
| --- | --- |
| `key` | Identifies the entry, and later decides where it is stored |
| `value` | The data. The cache does not look inside it |
| `expires_at` | When the entry stops being valid |
| `version` | Optional. Lets the cache reject outdated writes (see [how we keep the cache consistent](#cache-consistency)) |

## 5. High-Level Design

This level shows only the building blocks. It stays almost the same whatever the requirements are. The cache is a single box for now, and we open it in the next section.

<p><a name="hld-diagram"><img src="diagrams/distributed-cache-HLD.svg" alt="High-level design: the application uses cache-aside and writes around the cache to the database. Changes flow from the write-ahead log through CDC and a queue to the cache updater."></a></p>

| Building block | Responsibility |
| --- | --- |
| Application | Reads from the cache first, loads from the database on a miss, and deletes the key after a write. |
| Cache | Stores hot data in memory. |
| Database | The source of truth. It records every change in its write-ahead log (WAL). |
| Change data capture (CDC) | Reads committed changes from the WAL and publishes them to the queue. |
| Queue | Holds the changes until they are processed, even if the cache or the updater is down. |
| Cache updater | Sets the new value after an update, and deletes the key after a delete. |

Two patterns work together here:

- **Cache-aside for reads:** the application, not the cache, reads the database on a miss. The cache stays general, because it does not need to know anyone's schema.
- **Write-around for writes:** the application writes to the database and does not put the new value in the cache. It only deletes the old one.

### Read flow

<p><a name="read-flow-diagram"><img src="diagrams/read-flow.svg" alt="Read flow: a hit returns from the cache, and a miss loads from the database and fills the cache" width="650"></a></p>

The application writes a value to the cache only here, to fill it after a miss.

### Write flow

<p><a name="write-flow-diagram"><img src="diagrams/write-flow.svg" alt="Write flow: the application updates the database and deletes the key, then CDC and the queue bring the new value to the cache updater, which sets it in the cache"></a></p>

The updater sets the new value, so the next read is usually a hit. If the row was deleted instead of updated, it deletes the key.

**Why write to the database first?** If we deleted the key first, another request could miss, load the old value, and put it back before the database is updated.

**Why delete the key if the cache updater will set it anyway?**

- **The application's delete is fast.** CDC runs slightly behind the database, and the delete covers that gap.
- **The cache updater is reliable.** If the application crashes after the commit, or its delete fails, the change is still in the log. The updater replaces the old value and retries until it succeeds.

**Why does the application delete instead of setting the new value itself?** Two concurrent writers could update the cache in the opposite order from the database. The updater avoids this because the queue is partitioned by key, so changes to one key are processed in order.

> **In the interview:** keep this part to 3 to 5 minutes. Draw the user, application, cache, and database first, then add the CDC path when you ask "what if the delete fails?" Finish with *"The cache is one box for now. The interesting part is inside it, so let me zoom in."*

## 6. Zoom In: Inside the Cache Service

We start with one node and add a piece only when a requirement needs it. This is where the answers from information gathering change the design.

| Step | Add this | When | Skip it if |
| --- | --- | --- | --- |
| 1 | One cache node | Always | |
| 2 | Replicas | The database cannot survive losing the cache | A cold cache only makes things slower |
| 3 | Shards | Data or traffic exceeds one machine | Everything fits on one machine |
| 4 | Coordination service | There are shards to track, or replicas to promote | There is only one node |

### Step 1: One cache node

There are two places to run it.

**Option 1: Dedicated cache server.** The cache runs on its own server, and applications reach it over the network.

- **Pros:** all application servers share one copy, invalidation means deleting one key, and cached data survives application deployments.
- **Cons:** every request pays for a network call (about 1 ms), and it is another system to run.
- **Use it when:** many application servers need the same data, the data is too large for application memory, or changes must be visible to every server quickly. Examples are user sessions, product details, and search results.
- **Avoid it when:** even 1 ms is too slow, or the data is small and rarely changes.

**Option 2: In-process cache.** The cache lives in the application's own memory.

- **Pros:** very fast (about 100 ns), with no network call and nothing extra to run.
- **Cons:** every application server keeps its own copy, an update must reach all of them, and the cache is empty after each restart.
- **Use it when:** the data is small, read constantly, and can be slightly stale. Examples are feature flags, configuration, and country or currency lists.
- **Avoid it when:** the data is large, changes often, or must look the same on every server.

**Choice:** a dedicated cache server. It is shared, simple to invalidate, and scales separately from the application.

**Can a system use both?** Yes, and large systems often do. The in-process cache (L1) holds a few very hot items for a few seconds, and the dedicated cache (L2) holds everything else. For example, during a flash sale, each application server keeps the sale item in L1, so millions of reads do not all hit the same cache node. See [how we handle hot keys](#hot-keys).

**What is still wrong:** if this node fails, every read goes to the database.

### Step 2: Add replicas

We keep redundant copies of the cache on more than one node. One node is the **primary**, and the others are **replicas**, placed in different availability zones so that one zone failing does not take out every copy.

The primary handles requests and copies every write to its replicas. If the primary fails, a replica takes over with warm data, so the database is not flooded with misses. Replicas can also serve reads, if slightly older data is acceptable.

There are two ways to copy the writes.

**Option 1: Synchronous replication.** The primary sends the write to its replicas and waits for them to confirm before it replies to the application.

- **Pros:** if the primary fails, no confirmed write is lost, and the replica that takes over is up to date.
- **Cons:** every write is slower, because it waits for a network round trip to another zone. A slow or failed replica can also hold up writes.
- **Use it when:** losing a write is not acceptable, because the cache holds the only copy for some time. Examples are write-back caching and inventory reservations.

**Option 2: Asynchronous replication.** The primary replies to the application right away and sends the write to its replicas in the background.

- **Pros:** writes are fast, and a slow or failed replica does not affect them.
- **Cons:** replicas are slightly behind. If the primary fails, the last few writes can be lost.
- **Use it when:** the data can be reloaded from the database. Examples are product details, user profiles, and search results.

**Choice:** asynchronous replication. The database is the source of truth, so a lost entry only costs one extra read. A *lost delete* is more serious, because it leaves an old value in the cache, but the TTL limits how long that lasts.

**What is still wrong:** every node holds all the data, so we are still limited to one machine's memory and write capacity.

### Step 3: Add shards

We need sharding if **any one** of these exceeds a single machine: memory, request rate, or network. We do not need the exact number of shards to make this decision, so we call it N.

Each shard holds a different part of the data and has its own primary and replicas. If one shard's primary fails, the other shards are not affected.

**Which shard owns a key?**

The simple answer is `hash(key) % N`. But adding one shard changes N, and almost every key moves. That is nearly a cold cache.

**Consistent hashing** solves this. Shards and keys are both hashed onto a ring, and a key belongs to the first shard found going clockwise.

<p><a name="sharding-diagram"><img src="diagrams/Replication-and-Sharding.svg" alt="Consistent hashing ring with shards A, B, C, and D. Each shard has one primary and two replicas. A new shard E joins between D and A." width="450"></a></p>

In the diagram, A owns the keys between D and A. When shard E joins between them:

- **E takes over** the keys between D and E.
- **A keeps** the keys between E and A.
- **B, C, and D do not change.**

Only part of one shard's data moves. If a shard is removed, its keys go to the next shard clockwise in the same way.

**What is still wrong:** something has to know which shards are on the ring and which node is the primary of each. It must also notice when a primary fails and replace it.

### Step 4: Add a coordination service

We use a consensus-backed store such as ZooKeeper or etcd, so that everyone agrees on the state of the cluster. It has two jobs: keep the shard map, and handle failover.

**Job 1: Keep the shard map**

The shard map records which shards exist, their positions on the ring, and which node is the primary of each. The cache client uses it to find the right node:

1. When it starts, the client fetches the shard map from the coordination service and keeps a local copy.
2. For each request, it hashes the key and finds the shard on the ring.
3. It sends the request directly to that shard's primary.
4. When the map changes, the client is notified, or it fetches the new map after an error.

The client does **not** ask the coordination service on every request. That would add a network call each time and turn the service into a bottleneck. It also means a short outage there stops failovers and scaling, but not reads and writes.

**Job 2: Handle failover**

When a shard's primary fails:

1. Its heartbeats stop, and it is marked as failed.
2. One of that shard's replicas is promoted to primary.
3. The shard map is updated, and clients start using the new primary.
4. A new replica is started and copies the data.

The shard keeps its position on the ring, so no keys move during a failover.

Even without shards, we would still need this service to handle failover between a primary and its replicas.

## 7. Zoom In: How the Cache Manages Data

First we look inside a single node: how it stores, expires, and evicts data. Then we look at how writes keep the cache and the database in step.

### 7.1 Storage

- A **hash map** finds an entry by its key.
- **Doubly linked lists** keep entries in order of use. A read moves an entry to the front of a list, and eviction removes from the back. Our eviction policy uses two such lists (see [7.3](#73-eviction)).

Lookup, insert, and eviction all take constant time on average.

### 7.2 Expiry

Expiry removes entries whose TTL has passed. It works in two ways:

- **On read:** check the TTL, and treat an expired entry as a miss.
- **In the background:** sample keys regularly to remove expired ones that nobody reads.

### 7.3 Eviction

Eviction removes *valid* entries because memory is full. There are three main options.

**Option 1: LRU (least recently used).** Evict the key that has not been used for the longest time.

- **Pros:** simple, and adapts quickly to new trends.
- **Cons:** one large scan can push out all the hot data.
- **Use it when:** recent data is likely to be read again, such as sessions and feeds.

**Option 2: Segmented LRU.** Split the LRU list into **probation** and **protected**. New keys enter probation and move to protected when they are read again. Keys pushed out of protected return to probation, and eviction happens from probation.

- **Pros:** keys read only once never reach protected, so scans do little harm. It is nearly as simple as LRU.
- **Cons:** the two parts need sizing, often about 20% probation and 80% protected.
- **Use it when:** the cache serves mixed traffic, including crawlers or batch jobs.

**Option 3: LFU (least frequently used).** Evict the key with the fewest reads.

- **Pros:** resists scans, and keeps keys that stay popular.
- **Cons:** old favorites linger unless their counts decay, and new keys can be evicted too early.
- **Use it when:** popularity is stable, such as a product catalog.

**Choice:** segmented LRU. If a crawler reads a million old products once, plain LRU would evict the hot data to make room. With segmented LRU, those keys pass through probation and leave.

Whatever the policy, add shards before memory passes about 75–80%. If the hot data does not fit, keys are evicted before they are reused, and the load moves to the database.

### 7.4 Write policies

A write policy decides what happens to the cache and the database when data changes.

**Option 1: Write-through.** Write the new value to both the cache and the database, and confirm only when both have succeeded.

- **Pros:** the next read is a hit and sees the new value.
- **Cons:** every write is slower, and the cache fills with values nobody may read. If one of the two writes fails, they no longer match.
- **Use it when:** data is read right after it is written, such as user settings.

**Option 2: Write-around.** Write only to the database, and delete the old value from the cache. The next read loads the new value.

- **Pros:** the write path is simple, the cache holds mostly data that is actually read, and the database is always the source of truth.
- **Cons:** the first read after a write is a miss. If the delete fails, the old value stays until its TTL expires.
- **Use it when:** data is read much more often than it is written, such as product details and user profiles.

**Write-around with CDC** fixes both of these problems. The database records every change in its write-ahead log. CDC reads the log and sends each change through a queue to the cache updater, which sets the new value in the cache:

- If the application's delete fails, the updater still corrects the cache.
- The next read is usually a hit, because the new value is already there.
- The cost is an extra pipeline to run, and the updater is slightly behind the database. It also caches changed values that nobody may read.

**Option 3: Write-back.** Write to the cache and confirm right away. The cache writes to the database later, often in batches.

- **Pros:** the fastest writes. Many updates to one key can be combined into a single database write.
- **Cons:** if the cache fails before it writes to the database, those changes are lost.
- **Use it when:** writes are very frequent and losing a few seconds of them is acceptable, such as view counts and likes.

**Choice:** write-around with CDC. Our workload is mostly reads, the database stays the source of truth, and a failed delete cannot leave old data behind for long.

## 8. The Complete Design

<p><a name="complete-design-diagram"><img src="diagrams/complete-distributed-cache-HLD.svg" alt="Complete design: the cache client inside the application reads and writes a sharded, replicated cache managed by a coordination service. Database changes flow through CDC and a queue to the cache updater."></a></p>

Seen from outside, this is still the same system as in the high-level design. The read and write flows have not changed. Two details are not visible in the diagram:

- **The shard map comes first.** The cache client fetches it from the coordination service at startup and keeps a local copy, so it is not fetched on every request.
- **The cache updater also uses the cache client.** It has the same shard map and hash function as the application, so both always send a key to the same shard.

## 9. Follow-Up Questions

Everything up to here is the design to present. This section is for what the interviewer may ask next. Give the short answer first, and go deeper only when asked. Click a question to open it.

<a id="concurrency"></a>
<details>
<summary><strong>Q: How do you handle many requests on one cache node at the same time? (Concurrency)</strong></summary>

**Problem statement:** Assume that a large number of concurrent requests are forwarded to a single shard server. If the server uses the LRU algorithm, some of the requests will miss and write a new entry to the cache, while others will hit and read from it. These concurrent requests may compete with each other, so some locking may be required. However, locking the entire data structure for every read and write will heavily reduce performance. How would you deal with this problem?

**Why do the requests compete?** The server has many CPU cores, so many threads handle requests at the same time, and they all share the same hash map and linked lists in memory. With LRU, even a read changes shared data, because it moves the key to the front of the list. Suppose the list is `A → B → C → D`, and two reads arrive together:

- Thread 1 reads C and starts moving it to the front.
- Thread 2 reads D and starts moving it to the front.

Both see A as the current front, and both try to put their key before it. One overwrites the other's change, so a key can drop out of the list or the links can break.

**Why not lock the whole cache?** A single lock is safe, because only one thread can use the cache at a time. But every request then waits in one line, even when the keys are unrelated. A 16-core server does roughly the work of one core.

**So how do we keep the data safe without making everyone wait?**

- **Lock striping:** split the cache into chunks called stripes, for example 64, each with its own hash map, LRU lists, and lock. The key's hash picks the stripe, and a thread locks only that stripe. The others stay open. Any thread can use any stripe, but only one at a time. We use more stripes than cores, so two threads rarely need the same one.
- **One partition per core:** split the cache into one chunk per core, and let only that core's thread touch it. No locks are needed on the data. The cost is that a request must be passed to the thread that owns the key, and one busy chunk can overload its core. Dragonfly works this way.
- **Single thread:** one thread runs every command, one after another, so there is nothing to lock. It is simple and fast, because each command is a short memory operation, but it uses only one core for commands. Redis works this way.
- **Delayed LRU updates:** a read returns the value right away and only records that the key was used. The list is updated later, in batches, so reads do not wait for it. Caffeine works this way.

**Choice:** lock striping. It uses all the cores, and any thread can handle any request. Each stripe evicts its own keys, which has little effect on the hit ratio.

Striping does not help with a single very hot key, because all its requests go to the same stripe. See [how we handle hot keys](#hot-keys).

</details>

<a id="cache-consistency"></a>
<details>
<summary><strong>Q: How do you keep the cache and the database consistent?</strong></summary>

The cache and the database are two separate systems, so they cannot be updated at exactly the same moment. The cache can hold old data in four ways:

| What goes wrong | How we handle it |
| --- | --- |
| The application crashes or its delete fails after the database write | The cache updater corrects the key through CDC |
| Two writers update the same key at once | The application deletes instead of setting, and the queue keeps changes to one key in order |
| A replica is slightly behind its primary | Read from the primary when the latest value matters |
| A slow reader puts an old value back | Versions or leases, explained below |

The TTL is the last safety net for all of them: no old value can stay longer than that.

**The slow reader problem.** Even when every delete succeeds, an old value can get back into the cache. Suppose a price changes from $1,000 to $500:

| Time | What happens | Cache holds |
| --- | --- | --- |
| T1 | Reader asks the cache for `product:99` and gets a miss | Nothing |
| T2 | Reader reads $1,000 from the database, then is delayed | Nothing |
| T3 | Writer updates the price to $500, and the DB records it in the write-ahead log | Nothing |
| T4 | Writer deletes `product:99` from the cache | Nothing |
| T5 | Reader finally stores $1,000 | **$1,000 (stale)** |
| T6 | Cache updater reads the change through CDC and stores $500 | $500 |

**Between T5 and T6, the cache returns the wrong price.** The gap is usually short, because CDC runs only slightly behind the database. It is worse if the reader is so slow that T5 happens *after* T6: then $1,000 replaces $500 and stays until the TTL expires.

**Fix 1: Versions.** Each database row has a version number that goes up with every update. The delete removes the value but keeps the new version for a short time. The cache rejects any `set` with an older version.

| Time | What happens | Cache holds |
| --- | --- | --- |
| T1 | Reader gets a miss | Nothing |
| T2 | Reader reads $1,000, version 1, then is delayed | Nothing |
| T3 | Writer updates the price to $500 in DB, version 2 | Nothing |
| T4 | Writer deletes `product:99` from cache, passing version 2 | No value, version 2 |
| T5 | Reader tries to store $1,000, version 1. **Rejected** | No value, version 2 |
| T6 | Cache updater stores $500, version 2 | $500, version 2 |

Between T4 and T6, other readers get a miss and load $500 from the database. If T5 happens after T6, version 1 is still rejected. The version left behind at T4 is called a **tombstone**. It also stops a slow reader from bringing back a row that was deleted.

**Fix 2: Leases.** The cache tracks who is allowed to fill a missing key.

| Time | What happens | Cache holds |
| --- | --- | --- |
| T1 | Reader gets a miss and a token | Nothing |
| T2 | Reader reads $1,000, then is delayed | Nothing |
| T3 | Writer updates the price to $500 in the database | Nothing |
| T4 | Writer deletes `product:99`, which cancels the token | Nothing |
| T5 | Reader tries to store $1,000 with the cancelled token. **Rejected** | Nothing |
| T6 | Cache updater stores $500 | $500 |

Leases need no version in the database, but the cache must track the tokens. Facebook described this approach for Memcache.

**Choice:** write-around with CDC, versions, and a TTL.

</details>

<a id="cache-stampede"></a>
<details>
<summary><strong>Q: What is a cache stampede, and how do you prevent it?</strong></summary>

A popular key expires, and thousands of requests miss at once and hit the database.

| Technique | What it does |
| --- | --- |
| Request coalescing | Within one server, the first request loads the value and the others wait for it. |
| Distributed lock | Across servers, only the one that gets a short lock loads the value. |
| Origin shield | Across servers, a shared service in front of the database combines the requests again. |
| Early refresh | One request refreshes the key shortly *before* it expires. |
| TTL jitter | Adds randomness to TTLs, so keys loaded together do not expire together. |

Coalescing alone is not enough. With 100 application servers, 100 identical queries can still reach the database. A distributed lock or an origin shield solves this.

**Distributed lock.** All servers try to take a short lock for the key, and only the winner loads the value. In Redis, for example, it looks like this:

```text
SET lock:product:99 <random-token> NX PX 2000
```

The winner loads the value and releases the lock **only if the lock still holds its own token** (`PX 2000` means the lock expires after 2 seconds). If the winner takes longer than that, its lock expires and another server may take a new lock on the same key, with a different token. The token check prevents the slow winner from deleting that server's lock.

The other servers wait briefly, with jitter, and read the cache again.

Our API would need an atomic "set if absent" to support this. The leases described under [cache consistency](#cache-consistency) can do the same job, by giving only one reader a token at a time.

**Origin shield.** This is a service between the application servers and the database. On a miss, the servers ask the shield instead of the database:

1. 100 servers miss on `product:99` and ask the shield.
2. The shield sends **one** query to the database and holds the other requests.
3. When the value arrives, the shield returns it to all 100 servers.

Requests for the same key must reach the same shield node, so we route them by consistent hashing on the key. Otherwise, each shield node would send its own query. CDNs use the same idea to protect the origin server.

The cost is another service to run and scale, and it must know how to load the data.

**Choice:** request coalescing on every server, with a lock for hot keys and TTL jitter. This needs no new service. Add an origin shield if misses still put too much load on the database, or if many services load the same data.

</details>

<a id="failovers"></a>
<details>
<summary><strong>Q: How do you handle different failovers?</strong></summary>

Different parts can fail, and each one affects requests differently. The main rule is the same for all of them: the cache is not the source of truth, so a cache failure should make requests slower, not make them fail. This is called **failing open**.

> **Note:** The **user** is the end user of the application. The **client** is the system that talks to the cache directly, such as the application server.

#### 1. A follower fails

Users usually notice nothing. The primary keeps serving requests, and reads that went to this follower go to another node. A new follower is started and copies the data from the primary.

**Follow-up: What if the primary fails before the new follower is ready?** With two or more followers, another one is promoted. With only one, the shard is lost and we handle it as a whole shard failure (see 3).

#### 2. The primary fails

The coordination service notices the missing heartbeats and promotes a follower. This usually takes a few seconds, and only this shard's keys are affected.

- **Reads** go to a follower, or to the database with a limit on how many run at once.
- **Writes** still commit to the database, and the user still gets a success. The cache write is skipped.

**Follow-up: What happens if a write arrives while a new leader is being elected?** Suppose a price changes from $1,000 to $500 during the election. The application first writes $500 to the database, which works as usual. Then it tries to delete the old price from the cache, and that shard has no primary.

- **What the client sees:** the delete fails with a timeout, a refused connection, or a "not the primary" error. The client retries a few times, fetches the new shard map, and then gives up on the cache.
- **What the user sees:** a success, because the database write is done. The request may be slightly slower because of the retries. For a short time, a read from a follower may still show $1,000.
- **How we make sure the data is not lost:** $500 is saved in the database *before* we touch the cache, so the failover cannot lose it. The change is also in the write-ahead log, so the cache updater keeps retrying until the new primary accepts $500.

This works because the cache never holds the only copy. With write-back, it would, so we would need to save the write in a durable queue or replicate it synchronously before telling the user it succeeded.

**Follow-up: How often should the client retry?** Only 2 or 3 times within about 150 ms, with backoff and jitter. Unlimited retries tie up application threads and spread the outage.

**Follow-up: What if a delete fails during the failover?** The cache updater retries until the new primary accepts the change. The TTL is a safety net.

**Follow-up: Can data be lost?** The application does not lose data, because every write is already saved in the database. The *cache* can lose its most recent changes, because replication is asynchronous and they may not have reached the follower before the primary failed:

- **A lost value** is not a problem. The next read misses and loads it from the database.
- **A lost delete** can leave an old value in the cache until the cache updater corrects it or the TTL expires.

**Follow-up: What if the old primary is still running but cut off?** Two nodes could then both act as primary, which is called **split brain**. To prevent this, each new primary gets a higher **epoch** number, and nodes reject requests with an old one. A primary that loses contact with the coordination service also stops accepting writes when its lease ends.

#### 3. A whole shard fails

The primary and all its followers are gone, so every read for this shard's keys goes to the database. We combine identical requests and limit how many reach the database. A new, empty shard takes the same position on the ring and fills up as keys are read.

**Follow-up: Can the next shard on the ring take over the keys?** Yes, but there are two risks. The next shard takes the extra load and may fail too. And when the old shard returns, it may hold values that changed while it was away, so it must come back empty or check versions.

**Follow-up: Do the other shards keep working?** Yes, in our design. In Redis Cluster, check `cluster-require-full-coverage`: by default, the whole cluster stops serving when any slot has no owner.

#### 4. The coordination service fails

It runs on 3 or 5 nodes, so losing one changes nothing. If the whole service is down, clients keep using their local shard map, but no failover or scaling can happen.

**Follow-up: What if it stays down for a long time?** Primaries stop accepting writes when their leases end, because they cannot tell whether they have been replaced. Reads and database writes still work, but cached values can become old, up to their TTL.

#### 5. CDC, the queue, or the cache updater fails

New values stop flowing from the database to the cache, but the cache stays up to date through the normal read and write flow:

1. The application writes to the database and deletes the key from the cache, as usual.
2. The first read after that misses, and the application loads the new value from the database.
3. The application stores the new value in the cache, so later reads are hits.

No data is lost. The only cost is one extra miss for each changed key. When the pipeline returns, it continues from its last position in the log or queue.

**Follow-up: When can the cache hold old data in this case?** Only if something else goes wrong too, such as the application's delete failing. The updater is not there to correct it, so the old value stays until its TTL expires.

**Follow-up: What if it is down for hours?** The updates are delayed, not lost, as long as the log and queue keep the changes for that long.

#### 6. The entire cache fails

Every read goes to the database, which usually cannot handle the full traffic. We reject less important requests, limit how many reach the database, and serve the critical ones.

**Follow-up: How do you bring the cache back?** Gradually. An empty cache misses on everything, so we let traffic back in small steps, or load the most popular keys first.

#### 7. The database fails

Reads of cached keys still work, but misses and writes fail until the database recovers.

**Follow-up: Can we serve old data in the meantime?** Yes, if the business accepts it. We can keep serving values past their TTL until the database is back. We should not do this for data that must be correct, such as account balances.

</details>

<a id="monitoring"></a>
<details>
<summary><strong>Q: What do you monitor?</strong></summary>

- Hit ratio, overall and per shard
- p99 latency
- Memory use and evictions per second
- Requests per shard, to spot hot keys
- Replication lag
- Cache updater lag behind the database

If hit ratio falls and evictions rise, the hot data no longer fits in memory. Alert at about 75% memory use and add shards before that happens.

</details>

<a id="decisions"></a>
<details>
<summary><strong>Q: Why did you make these design choices?</strong></summary>

| Decision | Chosen | Rejected | Why |
| --- | --- | --- | --- |
| Deployment | Dedicated cache | In-process only | No duplicated memory, simple invalidation |
| Replication | Asynchronous | Synchronous | Cached data can be rebuilt |
| Partitioning | Consistent hashing | Modulo | Adding a shard moves a small share of keys instead of almost all |
| Routing | Cache client | Proxy | One less network hop |
| Eviction | Segmented LRU | Plain LRU | One large scan cannot push out the hot data |
| Writes | Write-around | Write-back | The database stays the source of truth |
| Invalidation | Application delete, plus CDC and cache updater | Application delete only | A crash or failed delete no longer leaves old data until the TTL |

</details>

<details>
<summary><strong>Q: A product's price changes from $1,000 to $500. Should the cache updater set the new value or just delete the key?</strong></summary>

A: Both end with the correct price. The difference is what the next read costs.

- **Set the new value (our choice):** the updater writes $500 to the cache, so the next read is a hit. The cost is memory: if 10,000 prices change overnight, all 10,000 enter the cache, even if nobody views those products.
- **Delete the key:** the next read misses and loads $500 from the database. Only values that are actually read take up memory.

Setting works well when one database row is one cached value. If the cached value combines several tables, such as a full product page, the updater cannot build it from one change event, so deleting is simpler.

</details>

<details>
<summary><strong>Q: What if some shards on the ring get more load than others?</strong></summary>

A: With one position per shard, some shards own a larger part of the ring than others, and a new shard relieves only one neighbor. To fix this, each shard gets many positions on the ring, called **virtual nodes**. The load evens out, and a new shard takes a small part from many shards instead of a large part from one.

This balances the number of *keys*, not the *traffic*. One very popular key still needs the fixes in the hot key question below.

</details>

<details>
<summary><strong>Q: Where does the routing logic live, and how does the client know where to send a request?</strong></summary>

The routing logic can live in other places too:

| Who picks the shard | Benefit | Cost |
| --- | --- | --- |
| Cache client (chosen) | No extra network hop | A library to maintain in every language |
| Proxy in front of the cache | Simple clients | Extra hop, and another tier to run |
| Any cache node, which redirects | No separate routing tier | Extra hop when the client's map is out of date |

</details>

<a id="hot-keys"></a>
<details>
<summary><strong>Q: How do you handle hot keys?</strong></summary>

A: Hashing spreads *keys* evenly, but not *traffic*. One viral key can still overload its shard.

Adding shards does not help, because a key still lives on one of them. The options are:

1. **A small cache inside the application (L1):** the shared cache becomes L2. A short TTL, such as 10 seconds, limits staleness without telling every server about each change.
2. **Copies of the key:** store it as `key#1` to `key#10` on different shards and read one at random. Every copy must be invalidated.
3. **Reads from replicas:** simple, but limited by the number of replicas, and slightly stale.

**Choice:** L1, only for the keys that need it.

</details>

<details>
<summary><strong>Q: How does Redis handle eviction?</strong></summary>

A: Redis does not keep a global linked list, which would cost two pointers (16 bytes) per key. It stores a small 24-bit field per object, samples a few keys (5 by default), and evicts the best candidate.

For LFU, new keys start with a count of 5 so they are not evicted immediately, and counts decay over time. Redis does not offer segmented LRU, but Memcached uses a variant of it.

</details>

<details>
<summary><strong>Q: How do modern caches get the best of LRU and LFU?</strong></summary>

A: W-TinyLFU, used by Caffeine, puts a small LRU window (about 1%) in front of a main segmented LRU cache. New items get a chance to build up hits in the window. They enter the main cache only if their estimated frequency beats that of the item they would replace.

Frequencies are kept in a compact Count-Min Sketch and halved periodically, so old favorites fade.

</details>

<details>
<summary><strong>Q: Why have replicas if the data can be rebuilt?</strong></summary>

A: To protect the database, not the data. The database normally sees only the misses, so it is usually sized for a small part of the traffic. For example, if the hit ratio falls from 95% to 90%, database reads *double*. Losing a shard sends all of its reads to the database at once, and a replica avoids that.

</details>

<details>
<summary><strong>Q: How do you add a shard without hurting the hit ratio?</strong></summary>

A: Fill the new shard before it receives any traffic.

1. **Prepare:** start the new shard empty, with its replicas, and mark it as inactive. All reads and writes still go to the old shard.
2. **Copy:** copy its share of the keys in the background, at a limited speed, with their versions and remaining TTLs.
3. **Keep in sync:** during the copy, the old shard forwards every write and delete for those keys to the new shard. Versions stop the copy from overwriting newer values.
4. **Switch:** when the copy is complete, mark the new shard as active in the shard map. Clients then send requests for those keys to it. Some clients still have the old map for a short time, so the old shard forwards their requests to the new one.
5. **Clean up:** delete the moved keys from the old shard in the background. Waiting for their TTL also works, but deleting frees the memory sooner.

With virtual nodes, the keys come from several old shards, and each one follows the same steps.

**Is all of this always needed?** No. The simple way is to activate the empty shard right away and let it fill up through misses. This is fine if the moved share is small and the database can handle the extra reads.

</details>

<details>
<summary><strong>Q: How do you handle requests for keys that do not exist?</strong></summary>

A: They miss every time and always reach the database. Cache the "not found" result with a short TTL. If someone is sending random keys deliberately, a Bloom filter of valid keys can reject most of them.

</details>

<details>
<summary><strong>Q: Can the cache provide strong consistency?</strong></summary>

A: Not with this design. Replication is asynchronous, and the cache and database are updated separately. Versions and short TTLs narrow the window but do not close it. For data that must be correct, such as an account balance, read from the database.

</details>

<details>
<summary><strong>Q: What about very large values?</strong></summary>

A: They take up bandwidth and delay other requests on the same node. Set a maximum size, such as 1 MB. Compress them, split them into chunks, or keep them in object storage and cache only the reference.

</details>

<details>
<summary><strong>Q: Redis or Memcached?</strong></summary>

A: Memcached is a simple, multi-threaded cache for plain values. Redis adds data structures, scripting, replication, and clustering. I would pick Redis when I need atomic operations, such as version checks and locks, or built-in failover. I would pick Memcached for plain key-value caching.

</details>

## 10. Scenarios

### Scenario 1: E-commerce flash sale and product catalog

You are designing the caching layer for a global e-commerce site, such as Amazon or Shopify. A Redis cluster sits in front of a sharded PostgreSQL database. The site handles 100,000 reads per second and 5,000 writes per second.

The product service has three different kinds of data:

1. **Product descriptions and image metadata:** sellers update them rarely, a few times a month. They are read millions of times per day.
2. **Flash sale inventory (`stock_remaining`):** during a popular product drop, the count for a single product goes down thousands of times per second. It is shown live on the product page.
3. **Product page views (`views_count`):** the count goes up on every page load, about 100,000 times per second. It is shown as an approximate number, such as "1.2M views".

#### Questions

<details>
<summary><strong>Q1: Which write policy would you use for each of the three kinds of data, and why?</strong></summary>

A: Each one needs a different policy, because they differ in how often they change and how correct they must be.

| Data | Policy | Main reason |
| --- | --- | --- |
| Product details | Write-around with CDC | Rarely written, read constantly |
| Flash sale inventory | Redis gate, durable queue, final check in the database | Must never oversell, with thousands of updates on one row |
| Page views | Write-back | Constant writes, and an approximate number is fine |

**1. Product details: write-around with CDC**

- The application writes to the database and deletes the key. The cache updater then stores the new value.
- With only a few updates a month, an occasional miss costs almost nothing.
- We cache the image *references*, not the images. A CDN serves the images.
- Write-through also works. Its advantage is that a very popular product is replaced instead of deleted, which avoids a stampede. Its cost is that every write must update two systems.

**2. Flash sale inventory: a gate in Redis, then the database**

Writing straight to the database is correct but too slow. Every purchase updates the same row, and the database changes a row one update at a time. If each update takes 5 ms, that is only about 200 per second. So we use two layers:

1. **Redis is the gate.** Each request takes one unit in a single atomic step: if stock is above 0, subtract 1 and continue; otherwise, reject. With 1,000 phones and 500,000 buyers, only about 1,000 requests get through.
2. **A durable queue, such as Kafka, holds the accepted orders.** The database processes them at a steady pace.
3. **The database makes the final decision.** The update succeeds only if stock is above 0, so we never oversell, even if Redis is wrong.

The user sees "reserved" first, and "confirmed" once the database accepts the order.

Redis and the database each keep a count, for different jobs. Redis decides who gets to *try*, and the database decides who *gets* the item. Redis runs ahead of the database during the sale, so the cache updater must not touch this count. Copying the database's value back would reopen the gate.

**3. Page views: write-back**

- Each view adds 1 to a counter in Redis. Every few seconds, the new views are added to the database in one update.
- If Redis fails, we lose the last few seconds of views. That is fine for a number shown as "1.2M views".

</details>

<details>
<summary><strong>Q2: Two people try to buy the last item at the same moment. How do you avoid selling it twice?</strong></summary>

A: Two requests from different servers reach Redis at the same moment. Redis runs commands one at a time, and we make "check the stock and subtract 1" a single operation:

1. The first request reads 1 and subtracts 1, so the stock is now 0. Its order goes to the queue, and the database fulfills it.
2. The second request sees 0 and is rejected.

If the check and the subtraction were separate steps, both requests could read 1 and both would be accepted. The database also checks that stock is above 0 before it confirms an order, in case Redis is wrong after a failover.

</details>

<details>
<summary><strong>Q3: Redis lowers the stock, then the application server crashes before the order is saved. What happens?</strong></summary>

A: Redis shows 99, but the database still has 100 and no order exists. We undersell by one: an item looks sold, but nobody bought it. The customer sees an error and can try again.

- **Simple fix:** when Redis reaches 0 and the queue is empty, compare it with the database. If the database still has stock, put that number back into Redis. We must wait for the queue to empty, because queued orders have not been subtracted from the database yet.
- **Faster fix:** record each reservation with a 5-minute limit when the stock is lowered. If no order is confirmed in time, a worker returns the unit to Redis.

</details>

<details>
<summary><strong>Q4: The Redis primary fails in the middle of the flash sale. Can you oversell?</strong></summary>

A: Redis can let too many people through, but we still do not oversell.

Replication is asynchronous, so the new primary may be slightly behind. If the old one had counted down to 60 and the new one still shows 65, about 5 extra orders are accepted. The database makes the final decision: once its stock reaches 0, it rejects the remaining orders. Those customers saw "reserved", not "confirmed", so we apologize and do not charge them.

During the few seconds of the failover, we pause buying and ask customers to try again. We do not send them straight to the database, because the crowd would overload it.

</details>

<details>
<summary><strong>Q5: How do you count 100,000 views per second without overloading the database?</strong></summary>

A: We use write-back. Each view adds 1 to the product's counter in Redis, and every 10 seconds the new views are written to the database as one update per product. The database sees one update instead of thousands.

The risk is losing a few seconds of views if Redis fails before they are saved. That is fine for an approximate number.

If one product goes viral, all its views hit one key on one shard. To avoid that, each application server counts views in its own memory and sends the total to Redis once per second. With 100 servers, Redis gets about 100 updates per second for that key instead of 100,000.

</details>

#### Incident A: The old price is stuck

Product details use cache-aside and write-around. At 12:00:00 PM, a seller lowers a laptop's price from $1,000 to $500. The application updates PostgreSQL to $500 and deletes `product:99` from Redis.

Five seconds later, thousands of users still see $1,000 from Redis. The old price stays there until the 1-hour TTL expires.

<details>
<summary><strong>Q6: What exact order of events left $1,000 in Redis after the database was already updated to $500?</strong></summary>

A: This is the slow reader problem in cache-aside.

1. A reader misses in Redis and reads $1,000 from the database, then is delayed.
2. The seller's update writes $500 to the database and deletes the key from Redis.
3. The slow reader finally stores $1,000 in Redis.

The delete worked, but it happened *before* the old value was stored. Every later read is a hit on $1,000, so nobody checks the database until the TTL expires.

</details>

<details>
<summary><strong>Q7: What are two ways to prevent it?</strong></summary>

A: Use versions or leases, so Redis can reject the late write.

- **Versions:** $1,000 is version 1 and $500 is version 2. The delete removes the value but keeps version 2 for a short time. When the slow reader tries to store version 1, Redis rejects it.
- **Leases:** on a miss, the reader gets a token. The delete cancels the token, so the reader's late write is rejected.

Redis has neither built in, so a small Lua script checks the version or token before storing the value.

Adding CDC also helps, because it writes $500 soon after and corrects most cases. But a reader that is slower than CDC can still put $1,000 back, so we use it together with versions.

</details>

#### Incident B: Everyone arrives at once

At 12:05:00 PM, the flash sale countdown reaches zero. 80,000 users load the same page (`GET /product/flash-sku-1`) at the same moment, and its cache entry has just expired. The application runs on 100 stateless API servers behind a load balancer, and each server already combines its own identical requests.

<details>
<summary><strong>Q8: Why can 100 database queries still get through, even though each server combines its requests?</strong></summary>

A: Each server combines requests only in its own memory. The 80,000 users are spread over 100 servers, about 800 each. Every server turns its 800 requests into one query, but it does not know that the other 99 are doing the same. So the database still gets 100 identical queries at once.

**Follow-up: 100 queries does not sound like much. Is it really a problem?** For one simple query, probably not. It becomes a problem if the query is slow, if many products expire at the same moment, or if we grow to thousands of servers.

</details>

<details>
<summary><strong>Q9: How do you stop the stampede across all 100 servers?</strong></summary>

A: Prevent the miss first, and have a backup in case it still happens.

1. **Warm the cache (first choice).** We know when the sale starts, so we load the product into Redis a few minutes before, with a TTL longer than the sale.
2. **Refresh early.** While the product is popular, one request refreshes it shortly before it expires, so it does not disappear under load. This also covers products that go viral without warning.
3. **Lock on a miss (backup).** If the entry is still missing, only the server that gets a short lock in Redis queries the database. The other 99 wait briefly and read the new value from Redis.

If misses are still too heavy, an origin shield can combine the requests of all servers into one query.

</details>

## 11. References

- *Grokking the System Design Interview*, Educative: distributed cache chapter
- [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala): leases and hot keys
- [Redis key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [TinyLFU: A Highly Efficient Cache Admission Policy](https://arxiv.org/abs/1512.00727)

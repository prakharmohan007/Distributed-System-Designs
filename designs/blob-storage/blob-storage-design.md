# Blob Storage

## 1. Problem Statement

You are in a system design interview, and the interviewer says:

> *"We run a platform where users upload videos, photos, and documents. We need a service that stores these files and gives them back on request. How would you design it?"*

You ask how big the problem is, and they add:

> *"About 10 million uploads a day, 10 MB on average, but some files are several gigabytes. People read about ten times more than they upload. And we can never lose a file."*

So the task is to design a blob store, similar to Amazon S3. A **blob** (binary large object) is any file that we store as plain bytes, without looking inside it.

Two ideas shape the whole design:

- **Blobs are immutable.** A blob is never edited in place. Changing it means uploading a new version. Copies of the same data can therefore never disagree.
- **The bytes and the information about them are separate problems.** The bytes are huge and simple. The metadata (names, sizes, locations) is tiny but must always be correct. We store them in different systems.

## 2. Information Gathering

The goal is to ask the questions whose answers change the design.

<details>
<summary><strong>Question 1: How large are the files, on average and at most?</strong></summary>

> **Decides:** chunking, multipart upload, and how we handle small files.

- **Mostly large (MBs to GBs):** split files into chunks, so one file can spread over many disks. Uploads must be able to resume after a failure.
- **Mostly small (KBs):** the number of files becomes the problem, not their size. We pack many of them into one large file on disk.

</details>

<details>
<summary><strong>Question 2: How many uploads per day, and how long do we keep them?</strong></summary>

> **Decides:** total storage, and how much the cost per byte matters.

- **Fits on a few machines:** a simple replicated file server may be enough.
- **Petabytes, kept for years:** storage becomes the main cost, so we need erasure coding and cheaper tiers for old data.

</details>

<details>
<summary><strong>Question 3: What is the ratio of reads to writes, and are some files very popular?</strong></summary>

> **Decides:** whether we need a CDN and caching.

- **Reads are spread out:** the data nodes can serve them directly.
- **A few files get most of the reads:** put a CDN in front, so popular files rarely reach our storage.

</details>

<details>
<summary><strong>Question 4: Can files be edited in place?</strong></summary>

> **Decides:** how hard replication and consistency are.

- **No, only replaced:** each version is immutable, which makes copying and caching simple.
- **Yes, users change parts of a file:** this is closer to a file system or block storage, and it needs a different design.

</details>

<details>
<summary><strong>Question 5: Is it ever acceptable to lose a file?</strong></summary>

> **Decides:** the number of copies, and when we confirm an upload.

- **No:** confirm an upload only after several copies are on disk in different zones.
- **Yes, it can be recreated** (thumbnails, for example): fewer copies are enough, which is cheaper.

</details>

<details>
<summary><strong>Question 6: After an upload, how soon must the file be readable?</strong></summary>

> **Decides:** the consistency of the metadata.

- **Immediately:** metadata needs strong consistency, so a confirmed upload is always visible.
- **A short delay is fine:** metadata reads can go to replicas that are slightly behind.

</details>

<details>
<summary><strong>Question 7: Who can read the files?</strong></summary>

> **Decides:** access control and how we share links.

- **Everyone:** public files are easy to cache in a CDN.
- **Only some users:** every read needs a permission check, or a signed link that expires.

</details>

<details>
<summary><strong>Question 8: Do users need to list their files?</strong></summary>

> **Decides:** how we partition the metadata.

- **Yes:** keep names in sorted order, so that listing is one scan.
- **No, the application remembers the names:** partitioning by a hash of the name is simpler and spreads load evenly.

</details>

<details>
<summary><strong>Question 9: One region or many?</strong></summary>

> **Decides:** whether we copy data between regions.

- **One region:** copies in three availability zones protect against losing a data center.
- **Many regions:** we also copy data to another region in the background, for disaster recovery or faster reads.

</details>

### If time is short

Ask about **file size, total volume, durability, and consistency** first. Then repeat the answers back to the interviewer, so that you both agree on what you are building.

## 3. Requirements

This walkthrough assumes: files range from KBs to several GBs, they are replaced but never edited, they must never be lost, and a finished upload must be readable immediately.

### Functional

| Requirement | Why |
| --- | --- |
| Create a container | Groups blobs, and gives us one place to set access rules |
| Upload a blob, including very large ones | The core feature. Large uploads must resume, because long uploads often fail |
| Download a blob, or part of it | Video players jump to the middle of a file without downloading all of it |
| Delete a blob | Users expect it, and the law may require it |
| List the blobs in a container | Users need to see what they have stored |
| Public and private access | Some files are for everyone, others only for their owner |

### Non-Functional

| Requirement | Target | Why |
| --- | --- | --- |
| Durability | No confirmed file is ever lost | An outage is temporary, but a lost file is gone forever |
| Availability | 99.99% | Applications depend on it to show their content |
| Scalability | Grows by adding machines | The data only ever increases |
| Consistency | A confirmed upload is visible immediately | Users expect to see what they just uploaded |
| Throughput | More important than latency | For large files, transfer time matters more than the first few milliseconds |
| Cost | As few extra bytes as possible | At petabyte scale, storage is the largest bill |

**Durability is not the same as availability.** Durability asks "is the file still there?" Availability asks "can I read it right now?" When they conflict, we choose durability.

### Estimates

| What | Calculation | Result |
| --- | --- | --- |
| Uploads | 10M a day | About 116 per second |
| Data in | 10M x 10 MB | 100 TB a day, about 1.2 GB/s |
| Data out | 10 times the uploads | About 12 GB/s, or 35 GB/s at a 3x peak |
| New data per year | 100 TB x 365 | About 36 PB |
| With 3 copies | 36 PB x 3 | About 110 PB |
| Metadata per year | 3.65B blobs x about 500 bytes | About 2 TB |

These numbers tell us two things:

1. **Metadata is tiny compared with the data**, about 2 TB against 36 PB. They need different systems.
2. **The number of copies decides the cost.** Going from 3 copies to 1.5 saves about 55 PB a year.

### Out of Scope

- Editing part of a file
- Searching inside files
- Processing files, such as video transcoding
- Billing

## 4. API Design

```text
PUT    /{container}                        -> create a container
PUT    /{container}/{blob}                 -> upload a blob
GET    /{container}/{blob}                 -> download a blob
DELETE /{container}/{blob}                 -> delete a blob
GET    /{container}?prefix=&cursor=&limit= -> list blobs, one page at a time
```

For large files, **multipart upload** splits one upload into several requests:

```text
POST /{container}/{blob}?uploads                 -> upload_id
PUT  /{container}/{blob}?uploadId=...&part=1     -> part 1 saved
POST /{container}/{blob}?uploadId=...&complete   -> blob created
```

A few details worth saying out loud:

- **Range reads:** a `Range: bytes=1000-1999` header returns only those bytes.
- **Safe retries:** uploading the same blob or part again replaces it, so the client can retry.
- **Conditional writes:** an `If-Match` header means "replace this only if nobody has changed it since I read it."
- **Paging uses a cursor** (the last name returned), not an offset. An offset gets slower with every page.
- **Folders are not real.** `photos/2026/cat.jpg` is one long name. A "folder" is a listing with the prefix `photos/2026/`.

## 5. Building Blocks

Four components do the main work:

| Component | Role | Question it answers |
| --- | --- | --- |
| **Frontend servers** | Receive requests, check permissions, and move bytes between the client and the data nodes | "What does the client want?" |
| **Metadata service** | Knows which blobs exist and which chunks they are made of | "What is in this blob?" |
| **Placement service** | Knows which data nodes hold each volume, and keeps enough healthy copies | "Which machines have it?" |
| **Data nodes** | Store the bytes on disk | "Here are the bytes" |

The supporting components are:

| Component | Role |
| --- | --- |
| Load balancer | Spreads requests over the frontend servers |
| Rate limiter | Stops one user from using all the capacity |
| CDN | Serves popular files from close to the user |
| Background workers | Clean up deleted data, look for corrupted data, and move old data to cheaper storage |
| Monitoring | Alerts on failed disks, low free space, and slow repairs |

**What about the "manager node"?** Many courses describe one manager that handles both metadata and placement. That is easier to draw, but the manager becomes a bottleneck and a single point of failure. We split it in two, because the jobs are different: metadata grows with the number of *blobs*, and placement grows with the number of *machines*.

### Three words to know

- **Chunk:** a piece of a blob, up to 64 MB.
- **Volume:** a large file on disk, about 100 GB, that holds many chunks from many blobs.
- **Replica:** one copy of a volume. Each volume has three, on three different data nodes.

## 6. High-Level Design

<p><a name="hld-diagram"><img src="diagrams/blob-storage-HLD.svg" alt="High-level design: the client uploads through a load balancer to the frontend servers. The frontend picks a volume using the placement service, streams chunks to the primary data node, which copies them to two other zones, and then saves the chunk list in the metadata service. A CDN serves popular downloads. The four main components are red, and the supporting ones are yellow."></a></p>

**Red boxes are the main components.** Draw these four first, because the rest of the interview is about them. **Yellow dashed boxes are supporting components.** Mention them briefly, and go deeper only if asked.

The numbers follow an upload. A download uses the same boxes in a different order: get the chunk list, find the nodes, then stream the bytes back.

**File bytes only take the thick blue path.** The metadata and placement services exchange small messages, so large files never slow them down.

### How a blob is found

This is the most important idea in the design. Finding a piece of a blob takes three lookups, each with a different owner:

| Lookup | Owner | Changes when |
| --- | --- | --- |
| `video.mp4` -> chunk A, in **volume 17** | Metadata service | A user uploads or deletes |
| volume 17 -> **nodes 3, 48, and 91** | Placement service | A node fails or data moves |
| chunk A -> **position 0** in volume 17 | Data node | A volume is cleaned up |

Because the layers are separate, each can change alone. If node 48 dies, only the middle lookup changes. No blob's metadata is touched.

> **In the interview:** draw the four red components, then say *"The metadata says which volume, the placement service says which nodes, and the data node says which position."* Then ask the interviewer which part to open first.

## 7. Zoom In: Data Nodes

A data node is a server with many disks, for example 36 disks of 20 TB. Its job is simple: store, return, and delete chunks. It knows nothing about users or file names.

### 7.1 Inside one data node

```text
Data node 3
├── Disk 1
│    ├── Volume 17:  [chunk A][chunk F][chunk G] -> new chunks go here
│    └── Volume 42:  [chunk D][chunk E]
├── Disk 2 ...
└── Index:  chunk A -> volume 17, position 0, 64 MB
```

- **Write:** add the chunk to the end of a volume with its checksum, save it to disk, then add it to the index.
- **Read:** find the position in the index, read the bytes, and verify the checksum.
- **Delete:** mark the chunk as dead. A background job called **compaction** later rewrites the volume without its dead chunks.

**Why not store each chunk as its own file?** With many small blobs, finding the file can cost more disk reads than reading it.

> **In the interview:** *"Every read first looks up where the chunk is. With one file per chunk, that index is too big to fit in RAM when blobs are small, so the lookup itself goes to disk. With volumes, the index is small enough to fit in RAM, so the only disk read is for the data. That matters because a hard disk can only do 100 to 200 random reads per second."*

**Note: when one file per chunk works.** If chunks are large, there are few files, and their index fits in RAM. A 20 TB disk holds only about 300,000 chunks of 64 MB, but 200 million blobs of 100 KB. So separate files are fine for a system that stores only large files, such as videos or backups. We still choose volumes, because users also upload small files, and because copying and repairing 200 volumes per disk is easier to track than every chunk.

### 7.2 Partitioning

Partitioning happens in two steps.

**Step 1: Split the blob into chunks.** A 150 MB blob becomes chunks of 64 MB, 64 MB, and 22 MB. The last chunk uses only the space it needs.

**Step 2: Put each chunk in a volume.**

```text
video.mp4
  chunk A (64 MB) -> volume 17 -> nodes 3, 48, 91
  chunk B (64 MB) -> volume 80 -> nodes 12, 55, 70
  chunk C (22 MB) -> volume 23 -> nodes 7, 31, 99
```

The chunks usually land in different volumes. A blob can therefore be larger than one disk, and its chunks can be read in parallel.

**How is the volume chosen?** There are two options.

**Option 1: Consistent hashing.** The chunk's ID decides where it goes.

- **Pros:** no need to store where each chunk is.
- **Cons:** adding a node forces existing data to move, and we have little control over where data goes.

**Option 2: Explicit placement.** We pick a healthy volume with free space, and record the choice.

- **Pros:** adding a node moves nothing, because it simply starts receiving new data. We can avoid full, slow, or failing nodes.
- **Cons:** we must store the location of every chunk.

**Choice:** explicit placement. Moving petabytes is expensive, and the location records are tiny in comparison.

**How does explicit placement pick a healthy volume?** Two components share the work:

1. **The placement service narrows the choice.** It gives each frontend a list of open volumes, leaving out any that are full, sealed, or on a failing node.
2. **The frontend makes the final pick.** For each chunk, it takes two volumes at random from its list and uses the less busy one.

So the choice is random, but only among good volumes. Partitioning discussed in more details in [how the frontend picks a volume](#volume-selection).

### 7.3 Replication

**We replicate volumes, not chunks.** Volume 17 lives on nodes 3, 48, and 91, so every chunk inside it has those same three copies.

This keeps the bookkeeping small. A 20 TB disk can hold 2 million chunks of 10 MB, but only 200 volumes. When the disk fails, we update 200 records instead of 2 million.

**Where do the copies go?** On three different nodes, in three different availability zones. Two copies on two disks of the same server would both be lost with that server.

**How is a chunk copied?** One replica is the **primary**:

1. The frontend sends the bytes to the primary.
2. The primary reserves space for the chunk, and forwards the bytes to the other two replicas as they arrive.
3. Each replica verifies the checksum and saves the bytes to disk.
4. When all three have confirmed, the primary confirms to the frontend.

**Why wait for all three copies?** Because we promised never to lose a confirmed file. Waiting for all copies normally means that one dead node blocks every write. Here it does not: we stop using that volume and continue on another one.

### 7.4 Replication or erasure coding?

Three copies are safe but expensive. **Erasure coding** splits the data into pieces and adds a few extra pieces, called parity. In a 6+3 scheme, 6 data pieces and 3 parity pieces go to 9 different nodes, and **any 6 of the 9** can rebuild the data.

| | 3 copies | Erasure coding (6+3) |
| --- | --- | --- |
| Disk space for 1 GB | 3 GB | 1.5 GB |
| Failures survived | 2 | 3 |
| Reading | From one node | Often from several nodes |
| Repairing 1 lost piece | Copy it once | Read 6 other pieces |
| Best for | New and popular data | Older, rarely read data |

**Choice:** use both. New data is written as three copies, which is fast and simple. When a volume is full and its data has cooled down, a background job converts it to 6+3.

### 7.5 Questions and trade-offs

<details>
<summary><strong>Q: Why 64 MB chunks?</strong></summary>

A: It is a balance.

- **Smaller chunks** mean more metadata and more requests for each file.
- **Larger chunks** mean fewer chances to read in parallel, and more work to redo when a write fails.

Anything from 4 MB to 64 MB is reasonable. Say your number and the reason for it.

</details>

<details>
<summary><strong>Q: Two chunks are written to the same volume at the same time. How do they not overwrite each other?</strong></summary>

A: The primary reserves space for each one. If chunk A is 64 MB and chunk B is 48 MB, A gets positions 0 to 64 and B gets 64 to 112. All three replicas use the same positions, so both chunks can be written at the same time.

If we do not know the size in advance, we reserve the full 64 MB (the maximum chunk size we configured), and compaction recovers what is not used.

**Is there a simpler way?** Yes, allow only one writer per volume at a time. Parallel writes then come from having thousands of open volumes.

</details>

<a id="node-dies-mid-write"></a>
<details>
<summary><strong>Q: A data node dies in the middle of writing a chunk. What happens?</strong></summary>

A: Say 40 MB of a 64 MB chunk was confirmed when node 48 died.

1. We close the chunk at 40 MB. Those bytes are safe on the two remaining nodes.
2. The volume is **sealed**, which means it accepts no more writes.
3. The rest of the data goes to a new chunk in a different volume.
4. The placement service makes a new third copy of the sealed volume in the background.

The client notices nothing. This is why chunks can have different sizes, and why we store each chunk's length.

</details>

<details>
<summary><strong>Q: What is the difference between a hole and an orphan?</strong></summary>

A: Both are wasted space, but they are found in different ways.

- **A hole** is reserved space where the write never finished. The chunk is not in the index, so the data node can find it alone. Compaction removes it.
- **An orphan** is a complete, healthy chunk that no blob points to, because the upload failed before the end. The data node cannot tell, because the chunk looks normal. Garbage collection must compare it with the metadata.

</details>

<details>
<summary><strong>Q: How quickly can we replace a failed disk?</strong></summary>

A: Fast repair matters, because data is lost only if more copies fail *before* the repair finishes.

Copying 20 TB onto one new disk at 200 MB/s takes about 28 hours. But the disk's 200 volumes have their other copies spread over many nodes, so many disks can share the work. With 1,000 disks doing 20 MB/s each, it takes about 17 minutes. In practice we slow this down, to leave room for user traffic.

</details>

<details>
<summary><strong>Q: What if a disk silently returns wrong data?</strong></summary>

A: Every chunk has a checksum. If it does not match on a read, we read another copy and repair the bad one.

Some files are not read for years, so we cannot wait for a read to find the problem. A background job, called a **scrubber**, slowly reads all data and checks it.

</details>

<details>
<summary><strong>Q: Why 6+3 and not 10+4, which uses less space?</strong></summary>

A: Because of our three zones. 10+4 uses only 1.4 times the space, but it has 14 pieces. Across three zones, at least one zone holds 5 of them. Losing that zone loses 5 pieces, and 10+4 survives only 4.

With 6+3, each zone holds exactly 3 pieces, so we can lose a whole zone and still read everything.

</details>

## 8. Zoom In: Placement Service

The placement service is the **map and caretaker of the data nodes**. In other systems it is called the manager, master, or directory. It knows nothing about blobs or users, and no file bytes pass through it.

It has four jobs:

1. Create volumes, and choose which nodes hold them.
2. Track the health and free space of every node and disk.
3. Decide which volumes accept writes.
4. Repair volumes that lost a copy.

### 8.1 What it stores

```text
Node:    node 48   -> zone B, rack 12, healthy, last heartbeat 2s ago
Disk:    disk 48-7 -> node 48, 20 TB, 6 TB free
Volume:  volume 17 -> open, epoch 5, replicas on nodes 3 (primary), 48, 91
```

At 100 GB per volume, a year of data is about 365,000 volumes. That is only a few hundred MB of records, so **everything fits in memory**.

### 8.2 The life of a volume

```text
Open  ->  Sealed  ->  Erasure coded
```

- **Open:** accepts new chunks. We keep thousands of volumes open, so writes spread over many disks.
- **Sealed:** read-only, because it is full or lost a replica.
- **Erasure coded:** converted to save space, once its data is rarely read.

**How are nodes chosen for a new volume?** First remove the nodes that are unhealthy or nearly full. Then pick one in each zone, preferring those with more free space. Add some randomness, or a new empty node would receive every new volume and be overloaded.

### 8.3 Communication with the data nodes

| Message | When | Contains |
| --- | --- | --- |
| Registration | A node starts | Its zone, rack, and disks |
| Heartbeat | Every few seconds | Load, free space, and disk errors |
| Volume report | Every few hours | The full list of volumes it holds |
| Command | In the reply to a heartbeat | "Copy volume 17 from node 3", or "delete volume 9" |

The placement service knows what *should* exist, and the nodes report what *does* exist. Most of its work is closing the gap between the two.

### 8.4 Keeping it available and consistent

The placement service runs on 3 or 5 servers in a **primary-secondary** model. The primary makes all the decisions, such as creating, sealing, and repairing volumes, and copies every change to the secondaries.

**How is a change saved?** The primary writes the change to a log on its disk and sends it to the secondaries. The change is **committed** only when a majority of the servers, including the primary, have it on disk. This majority is called a **quorum**. With 5 servers, that is 3.

**Where is the data kept?** There is no separate database. Every server keeps the full volume map in memory, so lookups are fast. On disk, it keeps the log of changes and an occasional **snapshot** of the whole map. After a restart, it loads the last snapshot and applies the changes made since then.

**Who answers reads?** The primary does, and the secondaries can help. A secondary may be slightly behind, but that is safe, because data nodes check every request.

**What about heartbeats and free space?** They go to the primary, and stay only in its memory. They are out of date within seconds, so saving them is not worth the work. A new primary learns them again from the next heartbeats.

**How is availability maintained?**

- **A secondary fails:** nothing changes, as long as a majority is still running.
- **The primary fails:** the others elect a new one within seconds. Only a server that has every committed change can win, so none are lost.
- **The majority fails:** changes stop, but the frontends continue from their cached lists for a while.

So 3 servers survive 1 failure, and 5 survive 2.

**How is consistency maintained?** Suppose the network cuts the primary off from most of the other servers. They elect a new primary, so for a moment there are two. The old one cannot reach a majority, so it cannot commit anything. When the network recovers, it becomes a secondary and catches up. Two primaries can therefore never commit conflicting changes. This problem is called **split brain**.

> **In the interview:** the protocol that does all of this is **Raft**, which calls the primary the *leader* and the secondaries *followers*. You can also say that you would keep the volume map in etcd, which uses Raft internally.

### 8.5 Questions and scenarios

<details>
<summary><strong>Q: A data node stops sending heartbeats. What happens?</strong></summary>

A: We react in two steps, because one is cheap and the other is expensive.

1. **After about 30 seconds, the node is suspect.** Its open volumes are sealed, and new volumes replace them. This costs almost nothing.
2. **After about 15 minutes, the node is dead.** Its volumes are copied to other nodes. We wait this long because the node may only be restarting, and copying up to 720 TB for a restart would be wasteful.

Reads continue the whole time from the other two copies.

</details>

<details>
<summary><strong>Q: The dead node comes back. Can we trust its data?</strong></summary>

A: Not without checking. Each volume has an **epoch**, a number that goes up every time its set of replicas changes.

If the node returns with volume 17 at epoch 5, and the current epoch is 6, its copy is out of date. We do not read from it, and delete it once there are enough healthy copies.

</details>

<details>
<summary><strong>Q: Many volumes need repair at once. Which goes first?</strong></summary>

A: The ones closest to being lost. A volume with one copy left goes before a volume with two. Repairs also have a speed limit, so they do not slow down users.

</details>

<details>
<summary><strong>Q: Every node in one zone goes silent. Do we copy everything?</strong></summary>

A: No. A whole zone going silent is more likely a network or power problem than thousands of broken disks. Automatic repair pauses and alerts an engineer. Reads continue from the other two zones, and new volumes are created there until the zone returns.

</details>

<details>
<summary><strong>Q: The primary placement server fails. Could the new primary think that all nodes are dead?</strong></summary>

A: Yes, if we are careless. Heartbeats are kept in memory, so the new primary starts without any. It must wait for a full timeout before it marks any node as dead. Otherwise it would try to repair the entire cluster.

</details>

<details>
<summary><strong>Q: We add 50 empty nodes. Do we need to move data to them?</strong></summary>

A: Not right away. They start receiving new volumes immediately. Existing volumes move slowly in the background, only to even out free space and load.

</details>

## 9. Zoom In: Metadata Service

The metadata service turns a **name** into a **list of chunks**. It decides what exists: without a record here, a blob does not exist, even if its bytes are on disk.

It has two parts: stateless API servers, and a sharded, replicated database behind them.

### 9.1 What it stores

**Containers:** who owns the data, and who can access it.

| container_id | name | owner | access |
| --- | --- | --- | --- |
| c9 | my-videos | u42 | private |

**Blobs:** the current version of each name.

| container_id | blob_name | current_version | size | created_at |
| --- | --- | --- | --- | --- |
| c9 | video.mp4 | ver_8f3a | 150 MB | 2026-12-27 |
| c9 | photo.jpg | ver_2b71 | 3 MB | 2026-12-27 |

**Versions:** the details of one upload.

| version_id | container_id | blob_name | size | checksum | content_type |
| --- | --- | --- | --- | --- | --- |
| ver_8f3a | c9 | video.mp4 | 150 MB | ab12... | video/mp4 |
| ver_2b71 | c9 | photo.jpg | 3 MB | cd34... | image/jpeg |

**Chunks:** the pieces of a version, in order.

| version_id | chunk_id | volume | starts at | length | checksum |
| --- | --- | --- | --- | --- | --- |
| ver_8f3a | A | 17 | 0 | 64 MB | ... |
| ver_8f3a | B | 80 | 64 MB | 64 MB | ... |
| ver_8f3a | C | 23 | 128 MB | 22 MB | ... |
| ver_2b71 | K | 17 | 0 | 3 MB | ... |

**How do the tables connect?** Through `version_id`: name -> `current_version` -> all chunks with that `version_id`. The frontend creates this ID when an upload starts, and it is **unique across the whole system**, such as a UUID. Two blobs never share one, so their chunks cannot get mixed up.

**Why not number the versions 1, 2, 3 for each blob?** Two uploads at the same time would have to agree on who gets the next number. Unique IDs need no coordination.

**Why does a version also store the container and blob name?** So the link works in both directions. Background jobs often start from a version, and need to know which blob it belongs to.

**What if we keep old versions?** `current_version` holds only the latest one. When versioning is on, a small **history** table, stored next to the blob record, lists every version of a blob. Its key is `(container_id, blob_name, version_id)`.

There are also two working tables:

- **Upload sessions:** the finished parts of each multipart upload, and when it expires.
- **Cleanup queue:** old versions whose chunks can be deleted.

**What is missing on purpose?** The nodes. A chunk record says "volume 17", never "node 48".

### 9.2 The commit

An upload writes its version and chunk records first. Nobody can see them yet, because no blob points to them. The last step sets `video.mp4 -> ver_8f3a`.

That last step is **one small transaction on one shard**, so it either happens completely or not at all. This is the moment the blob exists. It works the same for a small photo and for a 5 TB file with about 80,000 chunks.

### 9.3 Partitioning

The metadata is too large and too busy for one machine, so we split it.

**The blobs table** has two options:

**Option 1: By a hash of the name.**

- **Pros:** load is spread evenly.
- **Cons:** listing one container must ask every shard.

**Option 2: By ranges of `(container_id, blob_name)`, in sorted order.**

- **Pros:** the blobs of a container are next to each other, so listing is one scan.
- **Cons:** names that increase over time, such as timestamps, all go to the same shard and make it hot.

**Choice:** ranges, because listing is a requirement. When a shard gets too large or too busy, it is split in two.

**The versions and chunks tables** are partitioned by a hash of `version_id`. We never list them across blobs, so even load matters more.

### 9.4 Replication

Each shard has three replicas in different zones, and uses Raft. A write is confirmed once a majority has saved it.

- **A confirmed upload survives a failure**, because at least two replicas have it.
- **A confirmed upload is visible immediately**, because the current version is read from the shard's primary.

Metadata needs as much protection as the data. If we lose it, the bytes are still on disk, but nobody knows which file they belong to. So we also keep regular backups.

### 9.5 Questions and trade-offs

<details>
<summary><strong>Q: A volume moves to a different node. What changes in the metadata?</strong></summary>

A: Nothing. Chunk A is still in volume 17. Only the placement service's record of volume 17 changes. This is the main reason volumes exist.

</details>

<details>
<summary><strong>Q: Is there any case where chunk records do change?</strong></summary>

A: Yes, one. When two half-empty volumes are merged into a new volume, their chunks get a new volume number. We copy the data first, then update the records, and delete the old volumes last.

If a volume is only rewritten under the same number, the positions change, but those are in the data node's index. Erasure coding also keeps the same number.

</details>

<details>
<summary><strong>Q: Two clients upload different files to the same name at the same time. What does a reader see?</strong></summary>

A: Always one complete file, never a mix.

1. **In the data nodes,** the two uploads are written independently. Each has its own version and its own chunks, so they never overwrite each other.
2. **In the metadata,** the name points to only one version at a time. Each commit moves that pointer, so the last upload to *commit* wins, even if it started first.
3. **The other version is no longer used.** The commit that replaces it also adds it to the cleanup queue, and its chunks are deleted later.

If a client must not overwrite someone else's change, it sends `If-Match` with the version it last saw. If the version has changed, the write is rejected.

</details>

<details>
<summary><strong>Q: What can we cache?</strong></summary>

A: Versions and chunk lists almost never change, so they cache very well. The current version of a name can change at any time, so we always read it from the metadata service.

</details>

<details>
<summary><strong>Q: Which database would you use?</strong></summary>

A: One with sorted keys, automatic splitting, and strong consistency, such as FoundationDB, CockroachDB, or Spanner. Sharded MySQL or PostgreSQL also works, but we would manage the splitting ourselves.

</details>

## 10. Zoom In: Frontend Servers

A frontend server is a **stateless coordinator**. It is the only component that clients talk to, and it stores nothing permanently. If one fails, any other can take over, so we scale by adding more. The network is usually its limit, because every byte passes through it.

### 10.1 Communication with the client

An upload is a normal HTTP `PUT` request whose body is a stream of bytes. It does not need a WebSocket, because the data flows in one direction only.

Before accepting any bytes, the frontend uses the request headers to check who the user is, what they may do, and whether they are over their limit.

### 10.2 Communication with the data nodes

The frontend does the chunking. It does not wait for a full 64 MB. It passes bytes on in small pieces as they arrive:

1. Read a small piece, about 1 MB, from the client (streaming).
2. Send it to the primary replica of the current volume.
3. When all three replicas confirm, remove it from memory.
4. At 64 MB, finish this chunk and start the next one in another volume.

So chunking is mostly counting. The frontend holds only a few MB per upload: the pieces that are not confirmed yet. If a data node fails, those are the pieces it sends to a new volume.

**Why not wait for the full chunk?** 1,000 uploads at once would need 64 GB of memory.

### 10.3 Communication with the placement service

The frontend asks two things:

- **For writes:** "Which volumes are open?" It keeps a list of a few hundred and refreshes it every few seconds.
- **For reads:** "Which nodes hold volume 17?" It asks once, then remembers the answer.

<a id="volume-selection"></a>**How does the frontend pick a volume?** It takes two at random from its list and uses the less busy one. The list includes how busy each volume's nodes are. The simpler options are worse:

- **Always the least busy volume:** every frontend sees a similar list, so they would all pick the same volume and overload it.
- **One at random:** some volumes get several large writes at once by bad luck.
- **Two at random, then the better one (chosen):** the choices stay spread out, and busy volumes are usually avoided.

If the chosen volume rejects the write, the frontend picks again.

**The list can be out of date, and that is safe.** Data nodes check every request, and reject a write to a sealed volume. An old list costs a retry, never wrong data.

> The placement service makes the decisions, the frontend remembers them, and the data nodes enforce them.

### 10.4 Communication with the metadata service

- **Start of an upload:** check that the container exists and that the user may write to it.
- **End of an upload:** save the chunk list and commit the blob, only after every chunk is confirmed on all three replicas.
- **Start of a download:** check access and get the chunk list.

### 10.5 Questions and trade-offs

<details>
<summary><strong>Q: Should clients talk to the data nodes directly instead?</strong></summary>

A: It saves bandwidth on the frontends, and it is a good choice for trusted internal clients. For a public service, it exposes our machines, and every data node would need to check permissions. We send all traffic through the frontends.

</details>

<details>
<summary><strong>Q: A data node is slower than the client. Does the frontend run out of memory?</strong></summary>

A: No. When its small buffer is full, the frontend stops reading from the client. TCP then slows the client down automatically. This is called **backpressure**. It also works for downloads, when the client is the slow side.

</details>

<details>
<summary><strong>Q: Do all bytes of an upload reach the same frontend server?</strong></summary>

A: Within one request, yes. The load balancer keeps a connection on the same server.

Separate requests can go to different servers, and that is fine. In a multipart upload, each frontend records its finished part in the metadata service, so any server can complete the upload. We do not need sticky sessions.

**What about anycast, where many sites share one IP address?** It normally leads to a load balancer in a nearby site, not directly to a frontend. If the network route changes during an upload, the connection breaks, and the client retries.

</details>

<details>
<summary><strong>Q: The frontend writes to volume 17, but one of its nodes died five seconds ago. What happens?</strong></summary>

A: The list is out of date, so the frontend tries volume 17. The primary cannot reach the dead node, so the write is not confirmed. The frontend continues on another volume and removes volume 17 from its list. The placement service seals and repairs volume 17 later.

</details>

<details>
<summary><strong>Q: The placement service is completely down. Can users still upload and download?</strong></summary>

A: Yes, for a while.

- **Downloads** work for every volume location that the frontend already knows.
- **Uploads** continue on the open volumes it already knows, until they are full.
- **What stops:** creating volumes and repairing lost copies.

This is why we keep many volumes open, and let the frontends remember a lot of locations.

</details>

<details>
<summary><strong>Q: Could a write succeed on a volume that was just sealed?</strong></summary>

A: No. Sealing tells the replicas that can be reached to reject writes. A write needs all three replicas, so one refusal is enough to stop it.

</details>

## 11. Workflows

### 11.1 Write

The client uploads `video.mp4`, which is 150 MB.

1. The load balancer sends the request to a frontend.
2. The frontend checks the user, their permissions, and their limits.
3. It picks an open volume from its list, and the primary reserves space.
4. It streams the bytes to the primary, which forwards them to the other two replicas.
5. After 64 MB, it finishes the chunk and continues in another volume. In total there are three chunks.
6. When all chunks are confirmed on all replicas, it checks the total size and checksum.
7. It saves the version and chunk records, then **commits** by pointing `video.mp4` to the new version.
8. The client receives `200 OK`.

**Why is the metadata last?** Look at what a crash leaves behind:

| Order | A crash in the middle leaves | Result |
| --- | --- | --- |
| Data first, then metadata (chosen) | Chunks that no blob points to | Invisible, and cleaned up later |
| Metadata first, then data | A blob that points to missing chunks | The user sees a broken file |

**For large files**, the client uses multipart upload. It sends parts in parallel, and retries only the parts that fail. The final `complete` request does steps 6 to 8 for the whole file.

### 11.2 Read

The client asks for bytes 100 MB to 140 MB of `video.mp4`.

1. If the CDN has the content, it answers, and the request stops here.
2. Otherwise a frontend checks the user's access and asks the metadata service for the current version and its chunks.
3. It finds the chunks that overlap the range: B (64 to 128 MB) and C (128 to 150 MB).
4. It looks up which nodes hold volumes 80 and 23.
5. It reads each chunk from a nearby healthy replica and verifies the checksums.
6. It streams the bytes to the client in the right order.

**If a replica is slow or broken,** the frontend reads from another one. For steady speed, it can ask a second replica when the first takes too long, and use whichever answers first.

### 11.3 Delete

Deleting has two parts: a fast one that the user sees, and a slow one in the background.

**Right away:**

1. The frontend checks that the user may delete the blob.
2. In one transaction, the metadata service removes the blob's record and adds its version to the cleanup queue.
3. The client receives `204 No Content`. New reads now return "not found".

**Later:**

4. After a waiting period, such as one day, a worker tells the data nodes to mark the chunks as dead.
5. Compaction rewrites the volumes without them, which frees the space.
6. The worker removes the version and chunk records.

**Why wait?** Someone may still be downloading the blob. The waiting period lets them finish.

**What about the CDN?** It may still have a copy, so we also ask it to remove the file. Short cache times limit the delay if that fails.

> **In the interview:** if you remember only one sentence for each flow, use these. Write: *data first, metadata last*. Read: *metadata first, then data*. Delete: *metadata now, data later*.

## 12. Follow-Up Questions

<details>
<summary><strong>Q: The frontend crashes after writing all chunks, but before the commit. What does the client see?</strong></summary>

A: The connection drops, and the client gets no answer. The blob does not exist, because the commit never happened.

The client sends the file again, and another frontend handles it. We cannot retry for the client, because nobody else has the bytes. The first set of chunks are now orphans, and garbage collection removes them.

</details>

<details>
<summary><strong>Q: And if it crashes just after the commit, before replying?</strong></summary>

A: The client sees the same thing, a dropped connection, but this time the blob exists. It cannot tell the difference, so a retry must be safe in both cases.

It is. The retry uploads a new version and points the name to it. The result is the same file, and the first version is cleaned up.

</details>

<details>
<summary><strong>Q: How does garbage collection avoid deleting an upload that is still in progress?</strong></summary>

A: This is the most dangerous mistake here, because the chunks of an unfinished upload look exactly like orphans.

- We set a maximum time for an upload, such as 24 hours, and reject commits that arrive later.
- We only delete chunks that are older than this limit and that no blob points to.
- Finished parts of a multipart upload are listed in its session, so they count as used until the session expires.

</details>

<details>
<summary><strong>Q: How do you handle a file that suddenly becomes very popular?</strong></summary>

A: The CDN absorbs most of it. Behind it, the frontends can cache popular chunks in memory. If that is not enough, we temporarily add more replicas of the volume.

Caching is simple here because a version never changes. If the version is part of the URL, the CDN can keep the file for a long time and never serve an old one.

</details>

<details>
<summary><strong>Q: What if most files are only a few KB?</strong></summary>

A: The volumes already help, because thousands of small files share one large file on disk. The metadata becomes the harder part: a 2 KB file with 500 bytes of metadata has a lot of overhead. We can store very small files directly in the metadata database, which also saves a trip to the data nodes.

</details>

<details>
<summary><strong>Q: How do you reduce the storage cost?</strong></summary>

A: Move data to cheaper storage as it gets older:

1. **New data:** three copies, for speed.
2. **Older data:** erasure coding, at 1.5 times the space instead of 3.
3. **Archive:** very cheap storage, where reading can take minutes or hours.

Customers set rules, such as "archive after 90 days". Compression helps for text and logs, but not for photos and videos, which are already compressed.

</details>

<details>
<summary><strong>Q: Do three copies protect against every kind of data loss?</strong></summary>

A: No. They protect against broken hardware, not against mistakes. If a user or a bug deletes a file, all three copies are deleted.

For that we need **versioning**, which keeps old versions for a while, a delay before data is really deleted, and locks for files that must not be deleted.

</details>

<details>
<summary><strong>Q: How do you share a private file?</strong></summary>

A: With a **signed URL**. The application creates a link that contains the file name, the allowed action, an expiry time, and a signature. The frontend verifies the signature, so the user does not need an account with us.

It works for uploads too. The user's browser sends the file straight to the blob store, and the application's own servers never carry the bytes.

</details>

<details>
<summary><strong>Q: How would you support several regions?</strong></summary>

A: Each region has its own complete system. After a commit, a background process copies the blob to the second region.

This is asynchronous, so if a whole region is lost, the last few seconds or minutes of uploads may be missing from the other one. Waiting for the second region would avoid this, but every upload would be slower. Most customers prefer the faster option.

</details>

<details>
<summary><strong>Q: How do you encrypt the data?</strong></summary>

A: We use TLS on the network. On disk, each blob is encrypted with its own key, and that key is encrypted with a master key kept in a key management service. The master key can be changed without encrypting all the data again.

</details>

<details>
<summary><strong>Q: What do you monitor?</strong></summary>

A:

- **Volumes with fewer than three copies.** This is the most important one, because it shows how close we are to losing data.
- How long repairs take
- Checksum errors found by the scrubber
- Free space, with enough time to order new hardware
- Error rate and p99 latency for uploads and downloads
- Size of the cleanup queue, and space used by orphans

</details>

<a id="decisions"></a>
<details>
<summary><strong>Q: Why did you make these design choices?</strong></summary>

| Decision | Chosen | Rejected | Why |
| --- | --- | --- | --- |
| Management | Separate metadata and placement services | One manager node | No single bottleneck, and each scales alone |
| Placement | Explicit, recorded | Consistent hashing | Adding nodes does not move data |
| Unit of replication | Volume | Chunk | Far fewer records to track and repair |
| Confirming a write | All three replicas | A majority | A failed replica means a new volume, not a blocked write |
| Storage format | Three copies, then erasure coding | Only one of them | Fast for new data, cheap for old data |
| Order of writing | Data, then metadata | Metadata first | A crash never leaves a broken blob |
| Metadata partitioning | Sorted ranges | Hash of the name | Listing a container is one scan |
| Data path | Through the frontend | Client to data node | Simpler and safer for a public service |

</details>

## 13. Scenarios

### Scenario 1: Video sharing platform

Users upload videos from their phones, often 2 GB or more and on unreliable networks. Viewers jump around in the video. Most views go to a few new videos, and most old videos are almost never watched.

<details>
<summary><strong>Q1: A user's connection drops at 90% of a 2 GB upload. What happens?</strong></summary>

A: The app uses multipart upload, so the file is sent as separate parts, for example 125 parts of 16 MB. When the connection returns, the app asks which parts were saved, sends only the missing ones, and then sends `complete`.

If the user never comes back, the session expires after a few days, and its parts are deleted.

</details>

<details>
<summary><strong>Q2: A viewer jumps to the middle of the video. Do we read the whole file?</strong></summary>

A: No. The player sends a range request for the bytes it needs. The chunk list tells the frontend which chunk contains them, and it reads only that part of the chunk.

</details>

<details>
<summary><strong>Q3: A video goes viral, with 100,000 viewers at once. What protects the data nodes?</strong></summary>

A: The CDN serves almost all of the views. For content it does not have yet, it combines identical requests, so our storage sees a few reads instead of thousands. The frontends also keep the popular chunks in memory.

</details>

<details>
<summary><strong>Q4: Videos older than a year are rarely watched, but take most of the space. What do you do?</strong></summary>

A: Convert them to erasure coding, which halves the space from 3 times to 1.5 times. They remain available immediately, only slightly slower.

I would not move them to an archive that takes hours to read, because a viewer who opens an old video expects it to play.

</details>

### Scenario 2: Company document storage

A company stores its contracts with us. The files are private and small, about 200 KB each. They are often replaced with a newer version, and losing one is a legal problem.

<details>
<summary><strong>Q5: Someone is downloading a contract while a colleague replaces it. What do they receive?</strong></summary>

A: The complete old contract. The download started with the chunk list of version 1, and the new upload created version 2 with different chunks. The chunks of version 1 are not deleted until the waiting period is over, so the download finishes normally. The next download gets version 2.

</details>

<details>
<summary><strong>Q6: Two employees edit the same contract and both upload it. How do you avoid losing one person's work?</strong></summary>

A: By default the last upload wins, and the first person's changes disappear from view. To prevent this, the application sends `If-Match` with the version that the employee started from. The first upload succeeds. The second is rejected because the version has changed, and the application asks that employee to merge the changes.

</details>

<details>
<summary><strong>Q7: An employee deletes a contract by mistake. Can you get it back?</strong></summary>

A: Yes, if versioning is on. A delete then only hides the file, and we can restore the previous version. For contracts, I would also turn on a retention lock, so that nobody can permanently delete them before a set date.

Without versioning, we have only the short waiting period before the data is really deleted, and we should not depend on that.

</details>

<details>
<summary><strong>Q8: A signed link to a private contract was shared outside the company. What now?</strong></summary>

A: Anyone with the link can use it until it expires, so we keep the expiry short, such as 15 minutes. To stop it immediately, we revoke the key that signed it. That also breaks every other link signed with the same key, so each application should have its own.

</details>

### Incident A: A zone goes dark

At 2:00 PM, one of our three zones loses power. A third of the data nodes disappear at once.

<details>
<summary><strong>Q9: Can users still download and upload?</strong></summary>

A: Yes, both.

- **Downloads:** every volume still has two copies in the other zones. Erasure-coded volumes have lost 3 of 9 pieces, and the remaining 6 are enough to rebuild the data, with slower reads.
- **Uploads:** open volumes with a replica in the lost zone are sealed. New volumes are created in the two remaining zones, still with three copies on three nodes. We move one copy back when the zone returns.
- **Metadata:** each shard still has two of its three replicas, which is a majority.

There is a short period of errors and retries while the system reacts.

</details>

<details>
<summary><strong>Q10: Should we start rebuilding the missing copies immediately?</strong></summary>

A: Not all of them. That would be a third of all our data, and the copying would slow down users. The zone will probably come back with its disks intact.

We pause the automatic mass repair, and only repair volumes that have lost a second copy. If the zone is permanently lost, an engineer starts the full rebuild.

</details>

### Incident B: The disks keep filling up

Users deleted 2 PB of files last month, but the used disk space has not gone down.

<details>
<summary><strong>Q11: Where did the space go, and how do you find the problem?</strong></summary>

A: Deleting only hides a file at first. The space is freed by background steps, so I check each one in order:

1. **Cleanup queue:** if it is growing, the workers are stuck or too slow.
2. **Dead space in volumes:** if chunks are marked as dead but still on disk, compaction is behind. This is the most likely cause.
3. **Orphans:** if many chunks belong to no blob, uploads are failing often, or garbage collection has stopped.
4. **Old versions and unfinished uploads:** with versioning on, a delete does not free anything. Unfinished multipart uploads also use space until they expire.

</details>

<details>
<summary><strong>Q12: Compaction is behind. Why not run it on every volume right away?</strong></summary>

A: Compaction reads and rewrites the live data in a volume, so it competes with users for the disks. We start with the volumes that have the most dead space. Cleaning a volume that is 80% dead rewrites 20 GB to free 80 GB. One that is 10% dead rewrites 90 GB to free only 10 GB.

</details>

## 14. References

- *Grokking the System Design Interview*, Educative: [blob store chapter](https://www.educative.io/courses/grokking-the-system-design-interview/design-of-a-blob-store)
- [The Google File System](https://research.google/pubs/the-google-file-system/): chunks and a single master
- [Windows Azure Storage](https://sigops.org/s/conferences/sosp/2011/current/2011-Cascais/printable/11-calder.pdf): sealing, and separating the storage layers
- [Finding a Needle in Haystack](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Beaver.pdf): packing small files into large volumes
- [f4: Facebook's Warm BLOB Storage System](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/muralidhar): erasure coding for older data

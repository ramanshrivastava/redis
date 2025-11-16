# Historical Timeline: Mini-Redis ↔ Redis Evolution

This document maps each Mini-Redis commit to the corresponding Redis version and historical context. Understanding **when** and **why** features were added helps you appreciate the design decisions.

---

## Timeline Overview

```
2009        2010        2012        2015        2018        2022        2025
 │           │           │           │           │           │           │
 ├─ 0.091   ├─ 1.1      ├─ 2.6      ├─ 3.0      ├─ 5.0      ├─ 7.0      ├─ 8.0
 │  First   │  AOF      │  Lua      │  Cluster  │  Streams  │ Functions │ Active-
 │  release │           │           │           │           │           │ Active
 │           │           │           │           │           │           │
 ├─ 1.0     ├─ 2.0      ├─ 2.8      ├─ 3.2      ├─ 6.0      │           │
 │  Stable  │  Replic.  │  PSYNC    │  GEO      │  Threaded │           │
 │          │           │           │           │  I/O, ACL │           │
```

---

## Detailed Timeline: Mini-Redis Commits ↔ Redis History

### **Phase 1: Event Loop & Networking (Commits 1.1-1.4)**

| Commit | Our Feature | Redis Ver | Date | Historical Context |
|--------|-------------|-----------|------|-------------------|
| **1.1** | Event loop (select) | 0.091 | 2009-03 | **Salvatore's first public release**<br>- Simple event loop with select()<br>- Single-threaded architecture<br>- ~2,000 LOC total<br>**Why**: Needed async I/O for handling multiple clients |
| **1.2** | TCP server socket | 0.100 | 2009-04 | **Multi-client support added**<br>- Non-blocking sockets<br>- Accept loop<br>**Why**: Scale beyond single client |
| **1.3** | RESP parser | 1.0 | 2009-09 | **Protocol stabilized (RESP1)**<br>- Arrays, bulk strings<br>- Simple and efficient<br>**Why**: Human-readable, parseable protocol |
| **1.4** | Client management | 1.0 | 2009-09 | **Client state tracking**<br>- Query/reply buffers<br>- Client flags<br>**Why**: Track per-client state for pipeline, pub/sub |

**Key Insight**: Redis chose **event-driven single-threaded** over multi-threaded from day one. Why?
- Simpler (no locks, no race conditions)
- Faster (no context switching)
- Sufficient (Redis is CPU-bound, not I/O-bound)

---

### **Phase 2: Data Structures (Commits 2.1-2.5)**

| Commit | Our Feature | Redis Ver | Date | Historical Context |
|--------|-------------|-----------|------|-------------------|
| **2.1** | SDS (Simple Dynamic Strings) | 1.0 | 2009-09 | **Binary-safe strings invented**<br>- O(1) length<br>- Pre-allocation<br>- C string compatible<br>**Why**: C strings (char*) can't handle binary data |
| **2.2** | Dict (hash table) | 1.0 | 2009-09 | **Incremental rehashing innovation**<br>- Two hash tables (ht[0], ht[1])<br>- Rehash during operations<br>**Why**: Avoid blocking on large hash tables |
| **2.3** | Linked list | 1.0 | 2009-09 | **Generic doubly-linked list**<br>- Used for lists, pub/sub, etc.<br>**Why**: O(1) head/tail operations |
| **2.4** | Skip list | 1.0 | 2009-09 | **Skip list for sorted sets**<br>- Probabilistic balancing<br>- Simpler than AVL/RB trees<br>**Why**: Good performance + simple implementation |
| **2.5** | Integer set | 2.0 | 2010-09 | **Memory optimization for sets**<br>- Compact encoding<br>- Automatic upgrade<br>**Why**: Many sets contain only integers |

**Key Insight**: Redis heavily optimizes for **memory efficiency** via:
- Compact encodings (intset, ziplist, listpack)
- Encoding-based polymorphism (same type, different storage)

**Historical Note**: Redis 2.0 introduced many memory optimizations because it was targeting **embedded systems** and **cloud environments** with limited RAM.

---

### **Phase 3: Object System & Commands (Commits 3.1-3.4)**

| Commit | Our Feature | Redis Ver | Date | Historical Context |
|--------|-------------|-----------|------|-------------------|
| **3.1** | Object system (robj) | 1.0 | 2009-09 | **Polymorphic object wrapper**<br>- Type + encoding<br>- Reference counting<br>- LRU field (24 bits)<br>**Why**: Type polymorphism, memory optimization |
| **3.2** | Database layer | 1.0 | 2009-09 | **Key-value database abstraction**<br>- Multiple databases (0-15)<br>- Separate expiration dict<br>**Why**: Logical separation of data |
| **3.3** | String commands | 1.0 | 2009-09 | **First commands: GET, SET, INCR**<br>- Integer encoding optimization<br>**Why**: Core use case - caching |
| **3.4** | Command dispatch | 1.0 | 2009-09 | **Command table + call() function**<br>- Arity checking<br>- Flags (write, read, etc.)<br>**Why**: Extensible command system |

**Key Insight**: The `robj` (Redis Object) design is brilliant:
```c
struct redisObject {
    unsigned type:4;      // 16 types max
    unsigned encoding:4;  // 16 encodings max
    unsigned lru:24;      // LRU time (16M seconds ≈ 194 days)
    int refcount;         // Reference counting
    void *ptr;            // Actual data
};
```
- Only 16 bytes on 64-bit systems
- Type + encoding allows automatic optimization
- LRU field enables approximate LRU eviction

---

### **Phase 4: More Data Types (Commits 4.1-4.4)**

| Commit | Our Feature | Redis Ver | Date | Historical Context |
|--------|-------------|-----------|------|-------------------|
| **4.1** | List commands | 1.0 | 2009-09 | **LPUSH, RPUSH, LPOP, RPOP, LRANGE**<br>- Originally used linked list<br>**Why**: Message queues, timelines |
| **4.2** | Set commands | 1.0 | 2009-09 | **SADD, SREM, SISMEMBER, SINTER**<br>- Hash table (dict) based<br>**Why**: Unique collections, tagging |
| **4.3** | Hash commands | 2.0 | 2010-09 | **HSET, HGET, HDEL, HINCRBY**<br>- Ziplist for small hashes<br>**Why**: Represent objects efficiently |
| **4.4** | Sorted set commands | 1.0 | 2009-09 | **ZADD, ZRANGE, ZRANK, ZSCORE**<br>- Skip list + hash table<br>**Why**: Leaderboards, priority queues |

**Key Insight**: Redis data types are designed for **specific use cases**:
- **Lists**: Timelines, queues, stacks
- **Sets**: Tags, unique collections, relationships
- **Hashes**: Objects, counters (per-field)
- **Sorted Sets**: Leaderboards, range queries, time series

**Evolution**:
- **Redis 1.0**: Linked list for lists
- **Redis 2.0**: Ziplist encoding for small lists/hashes
- **Redis 3.2**: Quicklist (hybrid) for lists
- **Redis 5.0**: Listpack (replaces ziplist)

---

### **Phase 5: Persistence (Commits 5.1-5.4)**

| Commit | Our Feature | Redis Ver | Date | Historical Context |
|--------|-------------|-----------|------|-------------------|
| **5.1** | RDB save (SAVE) | 1.0 | 2009-09 | **Blocking snapshot**<br>- Binary format<br>- Compression (LZF)<br>**Why**: Point-in-time backup |
| **5.2** | RDB background save (BGSAVE) | 1.0 | 2009-09 | **Fork-based non-blocking save**<br>- Copy-on-Write (COW)<br>- Child process writes to disk<br>**Why**: Avoid blocking clients during save |
| **5.3** | RDB load | 1.0 | 2009-09 | **Load RDB on startup**<br>- Checksum validation<br>- Type-aware deserialization<br>**Why**: Restore from snapshot |
| **5.4** | AOF basics | 1.1 | 2010-03 | **Append-Only File logging**<br>- RESP-format commands<br>- fsync policies (always, everysec, no)<br>**Why**: Durability (RDB can lose last few minutes) |

**Key Insight**: Redis offers **two persistence models**:

| Aspect | RDB | AOF |
|--------|-----|-----|
| **Format** | Binary snapshot | Text log (RESP) |
| **Size** | Compact | Larger |
| **Recovery** | Faster | Slower |
| **Durability** | Low (last save lost) | High (1 sec or 0 loss) |
| **Use Case** | Backups, fast restart | Durability, auditing |

**Evolution**:
- **Redis 1.0**: RDB only
- **Redis 1.1**: AOF added
- **Redis 2.4**: AOF rewriting (compaction)
- **Redis 4.0**: RDB-AOF hybrid format
- **Redis 7.0**: Multi-part AOF (base + incremental)

**Historical Note**: The `fork()` approach was controversial initially. Concerns:
- Memory usage (2x during COW)
- Latency spike during fork
- But it works! Copy-on-Write is efficient on modern kernels.

---

### **Phase 6: Expiration & Eviction (Commits 6.1-6.3)**

| Commit | Our Feature | Redis Ver | Date | Historical Context |
|--------|-------------|-----------|------|-------------------|
| **6.1** | Expiration (EXPIRE, TTL) | 1.0 | 2009-09 | **TTL support**<br>- Separate expiration dict<br>- Passive (on access) expiration<br>- Active (periodic) expiration<br>**Why**: Automatic cleanup, caching |
| **6.2** | Memory management (zmalloc) | 1.0 | 2009-09 | **Memory tracking wrapper**<br>- Global memory counter<br>- Used for maxmemory enforcement<br>**Why**: Know when to evict |
| **6.3** | LRU eviction | 1.3 | 2010-07 | **Approximated LRU eviction**<br>- 24-bit LRU field in robj<br>- Sample-based eviction (not true LRU)<br>**Why**: Enforce memory limits |

**Key Insight**: Redis's eviction is **approximated LRU**, not true LRU:
- True LRU needs a doubly-linked list of all keys (expensive)
- Redis samples N keys, evicts the oldest
- Good enough, much faster

**Evolution**:
- **Redis 1.0**: No eviction (maxmemory just errors)
- **Redis 1.3**: LRU eviction
- **Redis 4.0**: LFU eviction (Least Frequently Used)
- **Redis 4.0**: Better eviction pool (5 → 16 samples)

**Historical Note**: The 24-bit LRU field is clever:
- Stores time in seconds (not milliseconds)
- 2^24 seconds ≈ 194 days
- Wraps around (modulo arithmetic)
- Only updated periodically (not on every access)

---

## Beyond MVP: Redis's Evolution (Not in Mini-Redis)

### **Redis 2.0 (2010-09): Replication**

**Features**:
- Master-replica replication
- Full synchronization (RDB transfer)
- Command propagation

**Why**: High availability, read scaling

---

### **Redis 2.6 (2012-08): Lua Scripting**

**Features**:
- EVAL, EVALSHA commands
- Sandboxed Lua environment
- Atomic script execution

**Why**: Complex operations, stored procedures

**Historical Note**: Antirez chose Lua because:
- Small (~200KB)
- Fast
- Embeddable
- Good C API

---

### **Redis 2.8 (2013-04): Partial Resynchronization**

**Features**:
- PSYNC (partial resync after disconnection)
- Replication backlog

**Why**: Avoid full resync on network blips

---

### **Redis 3.0 (2015-04): Redis Cluster**

**Features**:
- Sharding across 16,384 hash slots
- Gossip protocol (no central coordinator)
- Automatic failover

**Why**: Horizontal scaling, no single point of failure

**Historical Note**: Cluster took **years** to stabilize. Why so hard?
- Distributed consensus (quorum)
- Split-brain scenarios
- Resharding complexity

---

### **Redis 3.2 (2016-05): Geo Commands**

**Features**:
- GEOADD, GEORADIUS, GEOSEARCH
- Based on sorted sets (geohash encoding)

**Why**: Location-based services

---

### **Redis 4.0 (2017-07): Modules API**

**Features**:
- Dynamic module loading
- Custom data types
- Custom commands

**Why**: Extensibility without forking

**Example Modules**:
- RedisJSON (JSON documents)
- RediSearch (full-text search)
- RedisGraph (graph database)
- RedisTimeSeries (time series)

---

### **Redis 5.0 (2018-10): Streams**

**Features**:
- XADD, XREAD, XRANGE
- Consumer groups
- Similar to Apache Kafka

**Why**: Event sourcing, message brokers

**Historical Note**: Streams were inspired by Kafka but simplified:
- No partitions (single log per stream)
- Consumer groups for parallel consumption
- Built-in data type (not separate system)

---

### **Redis 6.0 (2020-05): Threaded I/O & ACLs**

**Features**:
- Multi-threaded I/O (read/write)
- Commands still single-threaded
- ACLs (Access Control Lists)

**Why**: Better CPU utilization on multi-core

**Historical Note**: This was a **huge** change:
- Redis was always single-threaded
- I/O threads help with network overhead
- Core logic stays single-threaded (simplicity)

---

### **Redis 7.0 (2022-04): Redis Functions**

**Features**:
- FUNCTION LOAD (replaces EVAL)
- Persistent functions (stored in RDB)
- Library system

**Why**: Better than EVAL (persistent, organized)

---

### **Redis 8.0 (2024+): Active-Active Multi-Master**

**Features** (planned/experimental):
- Multi-master replication
- Conflict resolution

**Why**: Global distribution, write scaling

---

## Key Design Principles Throughout History

### 1. **Simplicity First**

Redis consistently chose simple solutions:
- Single-threaded (until I/O threads in 6.0)
- In-memory only (no complex query optimizer)
- Simple data structures (skip list vs B-tree)

### 2. **Performance Matters**

Every decision optimized for speed:
- Event-driven (no context switching)
- Compact encodings (ziplist, intset)
- Approximations (LRU, not true LRU)

### 3. **Memory is Precious**

Redis runs in-memory, so every byte counts:
- Object encodings (OBJ_ENCODING_INT for numbers)
- Compact data structures
- 24-bit LRU field (not 32-bit)

### 4. **Incremental Operations**

Avoid blocking at all costs:
- Incremental rehashing
- Background save (fork)
- Lazy free (background deletion)
- Active expiration (small batches)

### 5. **Protocol Simplicity**

RESP is human-readable, parseable, efficient:
- Telnet-friendly
- Easy to implement clients
- Extensible (RESP2 → RESP3)

---

## Lessons for Mini-Redis

1. **Start Simple**: Event loop + GET/SET is enough to learn core concepts
2. **Understand Trade-offs**: Why fork() over threads? Why approximate LRU?
3. **Incremental Complexity**: Each phase builds on previous
4. **Test Thoroughly**: Each commit should be stable
5. **Compare to Real Redis**: Understand what you simplified and why

---

## References

- **Redis Release Notes**: https://github.com/redis/redis/blob/unstable/00-RELEASENOTES
- **Antirez Blog**: http://antirez.com/latest/0
- **Redis History**: https://redis.io/docs/about/history/
- **Redis Commands Timeline**: https://redis.io/commands/ (see "Available since")

---

## Next Steps

Now that you understand Redis's evolution, you can appreciate **why** each phase of Mini-Redis is structured the way it is. Each commit maps to a real Redis feature, with historical context.

**Ready to start Phase 1?** Let's build the event loop! 🚀

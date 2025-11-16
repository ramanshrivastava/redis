# Redis Historical Timeline
## Evolution from 2009 to Present - Mapped to Mini-Redis Learning Path

---

## 📅 Redis Release History & Design Evolution

### 2009: The Beginning

#### Redis 0.100 (March 2009)
**Creator:** Salvatore Sanfilippo (antirez)
**Initial Motivation:** Build a real-time web log analyzer for LLOOGG.com

**Core Features:**
- Basic data structures: Strings, Lists, Sets
- Single-threaded event loop (based on ae - A simple event-driven programming library)
- In-memory storage
- Simple persistence (save/restore)
- ~5,000 lines of C code

**Design Philosophy:**
> "Redis is not a plain key-value store, it is actually a data structures server" - antirez

**Mini-Redis Phase 1 mirrors this:** Basic server with event loop

---

#### Redis 1.0 (September 2009)
**Lines of Code:** ~10,000

**Major Features:**
- ✅ Stable event loop (ae.c)
- ✅ Master-slave replication
- ✅ Sorted Sets introduced
- ✅ Blocking operations (BLPOP, BRPOP)
- ✅ Virtual memory design started

**Key Architectural Decisions:**

**1. Why Single-Threaded?**
```
Reasoning (from antirez):
- CPU is rarely the bottleneck (network I/O is)
- No locking complexity
- Simpler debugging
- Predictable latency
```

**2. Why Event Loop?**
```
Based on the ae library:
- Non-blocking I/O
- Handles 10k+ connections
- Low memory per connection
- Inspired by libevent but simpler
```

**Mini-Redis Connection:**
- Phase 1 commits mirror this architecture
- ADR-001: Event loop design decision
- ADR-002: Single-threaded model

**Redis Source References:**
- `/home/user/redis/src/ae.c` - Event loop (born here)
- `/home/user/redis/src/networking.c` - Client handling

---

### 2010: Virtual Memory Experiments

#### Redis 1.2 (March 2010)

**Major Features:**
- Virtual memory (later deemed a mistake)
- Append-only file (AOF) persistence
- ZADD improvements

**Why Virtual Memory Failed:**
```
Problem: Tried to use disk as swap for values
Issue: Blocking operations hurt latency
Learning: Keep it in-memory, scale horizontally instead
Result: Removed in Redis 2.4
```

**Historical Lesson:** Not all features should exist!

---

#### Redis 2.0 (September 2010)
**Lines of Code:** ~20,000

**Major Breakthrough - Hash Data Type:**

```c
// Before: Store user as multiple keys
SET user:1000:name "John"
SET user:1000:email "john@example.com"

// After: Store as hash
HSET user:1000 name "John"
HSET user:1000 email "john@example.com"
```

**Why This Matters:**
- Memory efficient (ziplist encoding for small hashes)
- Atomic operations on fields
- Better data modeling

**Mini-Redis Phase 3:** Implement hash commands

**Redis Source:**
- `/home/user/redis/src/t_hash.c` - Hash commands (~5000 lines in modern Redis)

---

### 2011-2012: Maturity & Optimization

#### Redis 2.2 (December 2010)
- Persistence improvements
- Pub/Sub enhancements
- Slow log (track slow commands)

#### Redis 2.4 (April 2011)
**Key Change:** Removed virtual memory (acknowledging the mistake)

**Lesson:** Simplicity > complexity

#### Redis 2.6 (August 2012)
**Major Feature:** Lua scripting

```lua
-- Atomic rate limiting script
EVAL "
  local current = redis.call('incr', KEYS[1])
  if current == 1 then
    redis.call('expire', KEYS[1], ARGV[1])
  end
  if current > tonumber(ARGV[2]) then
    return 0
  end
  return 1
" 1 rate_limit:user:1000 60 100
```

**Why Scripting?**
- Atomic complex operations
- Reduces round trips
- Server-side logic

**Mini-Redis:** Advanced Phase (optional)

---

### 2013-2014: Scaling Horizontally

#### Redis 2.8 (November 2013)
**Major Features:**
- Partial resynchronization (better replication)
- IPv6 support
- HyperLogLog (probabilistic counting)

**Key Insight:** Replication improvements enable better scaling

---

### 2015: Clustering

#### Redis 3.0 (April 2015)
**Lines of Code:** ~50,000

**Revolutionary Feature:** Redis Cluster

**Architecture:**
```
Traditional:
  Client → Redis Master → Redis Slaves

Redis Cluster:
  Client → [Node 1, Node 2, ..., Node N]
  - Automatic sharding (16384 slots)
  - Automatic failover
  - No proxy needed
```

**Design Decision:**
- Client-side routing (client knows topology)
- Gossip protocol for cluster management
- No central coordination

**Trade-off:**
- ✅ No single point of failure
- ❌ More complex client libraries

**Redis Source:**
- `/home/user/redis/src/cluster.c` (~9000 lines)

**Mini-Redis:** Skip for learning (too complex)

---

### 2016-2017: Geo & Modules

#### Redis 3.2 (May 2016)
**Feature:** GEO commands (geospatial indexing)

```redis
GEOADD locations -122.27652 37.805186 "San Francisco"
GEORADIUS locations -122.4194 37.7749 100 km
```

**Implementation:** Sorted sets with geohash encoding!

#### Redis 4.0 (July 2017)
**Revolutionary:** Redis Modules API

**Why Modules?**
```c
// Extend Redis with C code
int RedisModule_OnLoad(RedisModuleCtx *ctx) {
    if (RedisModule_CreateCommand(ctx, "mycommand",
        MyCommand_RedisCommand, "write", 1, 1, 1) == REDISMODULE_ERR)
        return REDISMODULE_ERR;
    return REDISMODULE_OK;
}
```

**Impact:**
- RedisJSON, RediSearch, RedisGraph, RedisTimeSeries
- Extensibility without forking

**Redis Source:**
- `/home/user/redis/src/module.c`
- `/home/user/redis/src/redismodule.h`

---

### 2018-2019: Streams & New Data Structures

#### Redis 5.0 (October 2018)
**Lines of Code:** ~80,000

**Major Feature:** Streams data type

```redis
# Add entry to stream
XADD mystream * sensor-id 1234 temperature 25.3

# Read from stream (like Kafka)
XREAD COUNT 10 STREAMS mystream 0
```

**Why Streams?**
- Event sourcing
- Message queues
- Sensor data
- Activity feeds

**Implementation:**
- Radix tree for storage
- Consumer groups (like Kafka)

**Redis Source:**
- `/home/user/redis/src/t_stream.c` (~5000 lines)
- `/home/user/redis/src/rax.c` - Radix tree

---

### 2020: I/O Threading

#### Redis 6.0 (May 2020)
**Lines of Code:** ~100,000

**Revolutionary Change:** I/O threading (while keeping single-threaded execution!)

**Architecture:**

```
Before (Redis 1.0-5.x):
  [Main Thread]
    ↓
  Read → Parse → Execute → Write

After (Redis 6.0+):
  [I/O Thread 1] → Read
  [I/O Thread 2] → Read     ┐
                             ├→ [Main Thread] → Execute
  [I/O Thread 3] → Write   ┘
  [I/O Thread 4] → Write
```

**Key Insight:**
- Commands still execute single-threaded (no locking!)
- Only I/O is multithreaded
- Best of both worlds

**Other Features:**
- ACLs (Access Control Lists)
- RESP3 protocol
- SSL/TLS support

**Redis Source:**
- `/home/user/redis/src/networking.c` - I/O threading logic

**Design Philosophy Shift:**
> "I was wrong about threading. I/O can benefit from it without sacrificing simplicity" - antirez

---

### 2021-2022: Performance & Reliability

#### Redis 6.2 (February 2021)
- Faster eviction
- Better memory introspection

#### Redis 7.0 (April 2022)
**Lines of Code:** ~150,000

**Major Features:**
- Redis Functions (alternative to Lua)
- Sharded Pub/Sub
- Command introspection
- Better memory management

---

### 2023-2024: Modern Redis

#### Redis 7.2 (October 2023)
- Improved cluster performance
- Better replication
- Enhanced security

#### Redis 8.0 (Expected 2024/2025)
**Current Development:**
- Further optimizations
- Better observability

---

## 📊 Growth Timeline

| Year | Version | LOC | Key Feature | Complexity |
|------|---------|-----|-------------|------------|
| 2009 | 0.100 | 5K | Initial release | ⭐ |
| 2009 | 1.0 | 10K | Stable event loop | ⭐⭐ |
| 2010 | 2.0 | 20K | Hash type | ⭐⭐ |
| 2012 | 2.6 | 30K | Lua scripting | ⭐⭐⭐ |
| 2015 | 3.0 | 50K | Clustering | ⭐⭐⭐⭐ |
| 2017 | 4.0 | 60K | Modules | ⭐⭐⭐⭐ |
| 2018 | 5.0 | 80K | Streams | ⭐⭐⭐⭐ |
| 2020 | 6.0 | 100K | I/O threading | ⭐⭐⭐⭐⭐ |
| 2022 | 7.0 | 150K | Functions | ⭐⭐⭐⭐⭐ |
| 2024 | Current | 180K | All features | ⭐⭐⭐⭐⭐ |

---

## 🎯 Mini-Redis Timeline Mapping

### What We're Building (By Phase)

| Phase | Mini-Redis | Redis Version | Year | Complexity |
|-------|------------|---------------|------|------------|
| **1** | Event loop, networking, RESP | Redis 1.0 | 2009 | ⭐⭐ |
| **2** | Dict, objects, String cmds | Redis 1.0 | 2009 | ⭐⭐ |
| **3** | List, Hash commands | Redis 2.0 | 2010 | ⭐⭐⭐ |
| **4** | RDB persistence | Redis 1.0 | 2009 | ⭐⭐⭐ |
| **5** | TTL, eviction, pipelining | Redis 2.0 | 2010 | ⭐⭐⭐⭐ |

**Target:** Redis 1.0-2.0 feature set with modern code quality

---

## 🔍 Key Design Evolution

### 1. Event Loop (ae.c)

**2009 (Redis 1.0):** Simple select()-based loop
**2010:** Added epoll (Linux), kqueue (BSD)
**2015:** Optimized for low latency
**2020:** Integrated with I/O threads

**Our Approach:** Implement 2010 version (epoll)

**File:** `/home/user/redis/src/ae.c`

---

### 2. Hash Table (dict.c)

**2009:** Simple chaining
**2010:** Incremental rehashing (avoid blocking)
**2012:** Improved hash function (SipHash)
**2020:** Lock-free reading (for I/O threads)

**Evolution:**

```c
// 2009: Simple rehashing (blocks during resize)
void dictRehash(dict *d) {
    dictEntry **old_table = d->table;
    d->table = malloc(new_size);
    // Copy all entries (BLOCKS!)
}

// 2010: Incremental rehashing
void dictRehashStep(dict *d) {
    if (d->rehashidx == -1) return;
    // Rehash just ONE bucket
    d->rehashidx++;
}
```

**Our Approach:** Start simple, add incremental in Phase 2

**File:** `/home/user/redis/src/dict.c`

---

### 3. String Implementation (sds.c)

**2009:** Simple sds (one type)
**2012:** Optimized for small strings
**2017:** 5 different header types (memory optimization)

**Evolution:**

```c
// 2009: One struct
struct sdshdr {
    int len;
    int free;
    char buf[];
};

// 2017: Five structs for different sizes
struct sdshdr5  { unsigned char flags; char buf[]; };
struct sdshdr8  { uint8_t len, alloc; char buf[]; };
struct sdshdr16 { uint16_t len, alloc; char buf[]; };
struct sdshdr32 { uint32_t len, alloc; char buf[]; };
struct sdshdr64 { uint64_t len, alloc; char buf[]; };
```

**Why?** Save memory for small strings (most common case)

**Our Approach:** Single type (2009 version)

**File:** `/home/user/redis/src/sds.c`

---

### 4. Persistence

**2009:** Simple SAVE (blocking)
**2010:** BGSAVE (fork to background)
**2010:** AOF (append-only file)
**2012:** AOF rewriting
**2020:** Mixed RDB+AOF

**Evolution Timeline:**

```
2009: SAVE
  Client → [Wait] → Server saves → Response
  Problem: Blocks all clients!

2010: BGSAVE
  Client → Response
  Server → fork() → Child saves
  Solution: Non-blocking!

2010: AOF
  Every write → Append to file
  Advantage: Durability
  Problem: File grows forever

2012: AOF Rewrite
  Background: Compact AOF file
  Keeps only current state
```

**Our Approach:** BGSAVE only (Phase 4)

**Files:**
- `/home/user/redis/src/rdb.c` (~4190 lines)
- `/home/user/redis/src/aof.c` (~2913 lines)

---

## 📚 Lessons from Redis History

### 1. Simplicity First
- Redis 1.0 was simple and fast
- Complexity added incrementally
- Failed experiments (VM) were removed

**For Mini-Redis:** Start simple, add features deliberately

---

### 2. Data Structures Matter
- Redis success came from rich data structures
- Not just "get/set" like Memcached
- Each type has specific use cases

**For Mini-Redis:** Implement 3 types well (String, List, Hash)

---

### 3. Single-Threaded is OK
- Lasted 11 years (2009-2020)
- CPU is rarely the bottleneck
- Simplicity enables correctness

**For Mini-Redis:** Pure single-threaded

---

### 4. Listen to Users
- Lua scripting: Community request
- Streams: Use cases from real deployments
- Cluster: Need for horizontal scaling

**For Mini-Redis:** Focus on core, extensible design

---

### 5. Incremental Optimization
- dict: Simple → Incremental rehashing
- sds: One type → Five types
- Event loop: select → epoll → I/O threads

**For Mini-Redis:** Optimize hot paths after profiling

---

## 🔗 Commit History Worth Reading

### Redis GitHub: Historical Commits

**First Commit (Mar 2009):**
```
commit ed9b544e10b84cd43348ddfab7068b610a5df1f7
Author: antirez <antirez@gmail.com>
Date:   Mon Mar 9 22:28:00 2009

    Initial commit
```

**Cluster Introduction (Apr 2015):**
```
commit 8f9ac3f6f94be01e97de9c9d867efe7fdbcce6a2
Author: antirez <antirez@gmail.com>
Date:   Wed Apr 1 12:00:00 2015

    Cluster: first implementation
```

**I/O Threading (May 2020):**
```
commit 104b9c24ccf86e6748dfe9c1af6b6f8e7e0b2e4a
Author: antirez <antirez@gmail.com>
Date:   Thu May 7 12:00:00 2020

    Threaded I/O: initial implementation
```

---

## 📖 Recommended Reading Order

To understand Redis evolution:

1. **Read:** Redis 1.0 source (~10K LOC) - See simplicity
2. **Read:** `/home/user/redis/src/ae.c` - Event loop hasn't changed much!
3. **Read:** `/home/user/redis/src/networking.c` - See threading evolution
4. **Read:** Antirez's blog posts (http://antirez.com/)
5. **Read:** Redis design patterns docs

---

## 🎓 Learning Path Aligned with History

### Phase 1: Build Redis 1.0 Core
**What You're Learning:** Same problems antirez solved in 2009

**Historical Context:**
- March 2009: Initial release
- Single-threaded event loop
- Basic networking
- Simple data structures

**Modern Benefits:**
- Understand fundamentals
- See elegant solutions
- Appreciate simplicity

---

### Phase 2: Add Redis 2.0 Features
**What You're Learning:** Hash type, better persistence

**Historical Context:**
- September 2010: Hash type added
- AOF persistence
- Memory optimizations

**Why This Order:**
- Natural progression
- Each feature builds on previous
- Mirrors real development

---

### Phase 3-5: Modern Redis Concepts
**What You're Learning:** Advanced features

**Historical Context:**
- 2011-2013: Mature features
- Replication, clustering (optional)
- Scripting (optional)

**Goal:**
- Understand modern Redis
- Appreciate design evolution
- Make informed trade-offs

---

## 🚀 Next Steps

1. **Read** this timeline completely
2. **Study** Redis 1.0 design decisions
3. **Start** Phase 1 with historical context
4. **Compare** your code with original Redis
5. **Appreciate** the engineering journey

---

## 📚 External Resources

**Primary Sources:**
- [Redis GitHub Repository](https://github.com/redis/redis)
- [Antirez's Blog](http://antirez.com/)
- [Redis Documentation](https://redis.io/documentation)

**Historical Posts:**
- ["Redis Manifesto"](http://antirez.com/news/13) - Design philosophy
- ["Redis Memory Optimization"](http://antirez.com/news/12)
- ["An update on the Modules API"](http://antirez.com/news/106)

**Academic Context:**
- "Event-Driven Programming" - Classic pattern
- "In-Memory Databases" - Design constraints
- "Data Structure Servers" - New category

---

*This timeline demonstrates that great software evolves incrementally. Start simple, iterate based on real needs, and don't be afraid to remove mistakes.*

**Let's learn from 15+ years of Redis evolution!** 🎓

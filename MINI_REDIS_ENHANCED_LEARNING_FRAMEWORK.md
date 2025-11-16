# 🎓 Enhanced Approach: Mini-Redis Learning Project
## Historically-Grounded, Reasoning-Based Implementation

---

## 📋 Framework Overview

This is not just a "build Redis from scratch" tutorial. This is a **reasoning-based learning framework** that helps you understand:

- **Why** Redis was designed the way it was
- **What** trade-offs were made at each decision point
- **How** Redis evolved from a simple caching server to a full-featured data platform
- **When** specific features were added and what problems they solved

---

## 🆕 New Framework Components

### 1. Architecture Decision Records (ADRs)

Each commit includes an ADR documenting:

- **Context**: What problem are we solving?
- **Decision**: What approach did we choose?
- **Rationale**: Why this over alternatives?
- **Redis Reference**: How does real Redis handle this?
- **Historical Context**: When/why was this added to Redis?
- **Trade-offs**: What did we gain/lose?
- **Learning Outcomes**: What should you understand after this?

### 2. Historical Technical Timeline

Each commit maps to Redis's evolution:

| Commit | Feature | Redis Version | Year | Historical Context |
|--------|---------|---------------|------|-------------------|
| 1.1 | Event loop basics | Redis 0.091 | 2009 | Salvatore's first event loop |
| 1.2 | TCP server | Redis 0.100 | 2009 | Basic networking |
| 2.1 | SDS implementation | Redis 1.0 | 2009 | Binary-safe strings |
| 3.1 | Dict with rehashing | Redis 1.0 | 2009 | Incremental rehashing |
| 5.1 | RDB snapshots | Redis 1.0 | 2009 | COW-based persistence |
| 5.2 | AOF logging | Redis 1.1 | 2010 | Durability improvement |

### 3. Learning Checkpoints

After each phase:

- **Comprehension Quiz**: Questions about design decisions
- **Hands-on Exercise**: Extend the feature
- **Debugging Challenge**: Fix intentional bugs
- **Code Reading**: Study equivalent Redis code
- **Performance Analysis**: Benchmark and understand bottlenecks

### 4. Comparative Code Analysis

Side-by-side comparison documents:

```c
// mini-redis/src/ae.c (OUR VERSION - 500 lines)
int aeProcessEvents(aeEventLoop *eventLoop, int flags) {
    // Simplified event processing
    // ...
}

// redis/src/ae.c (REAL VERSION - 511 lines)
// References: line 353, handles before/after sleep hooks
// Supports multiple I/O multiplexing backends
```

---

## 📊 Project Structure

```
mini-redis/
├── README.md                      # Project overview
├── LEARNING_GUIDE.md              # How to use this project for learning
├── HISTORICAL_TIMELINE.md         # Maps commits to Redis history
│
├── docs/
│   ├── adrs/                      # Architecture Decision Records
│   │   ├── 001-event-loop-design.md
│   │   ├── 002-resp-protocol.md
│   │   ├── 003-sds-vs-cstring.md
│   │   ├── 004-dict-rehashing.md
│   │   ├── 005-object-system.md
│   │   ├── 006-skiplist-vs-btree.md
│   │   ├── 007-rdb-format.md
│   │   ├── 008-fork-based-persistence.md
│   │   └── ...
│   │
│   ├── comparisons/               # Mini vs Real Redis
│   │   ├── event-loop-comparison.md
│   │   ├── data-structures-comparison.md
│   │   ├── persistence-comparison.md
│   │   └── ...
│   │
│   ├── diagrams/                  # Visual architecture
│   │   ├── execution-pipeline.svg
│   │   ├── event-loop-flow.svg
│   │   ├── object-model.svg
│   │   ├── rdb-save-flow.svg
│   │   └── ...
│   │
│   ├── checkpoints/               # Learning checkpoints
│   │   ├── phase1-checkpoint.md   # Event Loop & Networking
│   │   ├── phase2-checkpoint.md   # Data Types
│   │   ├── phase3-checkpoint.md   # Advanced Types
│   │   ├── phase4-checkpoint.md   # Persistence
│   │   └── ...
│   │
│   └── references/                # Redis references
│       ├── peps-referenced.md     # Relevant design docs
│       ├── redis-commits.md       # Key commits
│       ├── papers.md              # Academic papers
│       └── talks.md               # Conference talks
│
├── src/
│   ├── ae/                        # Phase 1.1
│   │   ├── ae.h
│   │   ├── ae.c                   # Event loop core
│   │   ├── ae_select.c            # select() backend
│   │   ├── ae_epoll.c             # epoll() backend
│   │   └── README.md              # Phase-specific learning guide
│   │
│   ├── networking/                # Phase 1.2-1.3
│   │   ├── anet.h
│   │   ├── anet.c                 # Low-level socket ops
│   │   ├── networking.c           # RESP parser, client mgmt
│   │   └── README.md
│   │
│   ├── datastructures/            # Phase 2
│   │   ├── sds.h, sds.c
│   │   ├── dict.h, dict.c
│   │   ├── adlist.h, adlist.c
│   │   ├── skiplist.h, skiplist.c
│   │   ├── intset.h, intset.c
│   │   └── README.md
│   │
│   ├── object/                    # Phase 2
│   │   ├── object.h, object.c
│   │   └── README.md
│   │
│   ├── db/                        # Phase 2
│   │   ├── db.h, db.c
│   │   ├── expire.c
│   │   ├── evict.c
│   │   └── README.md
│   │
│   ├── commands/                  # Phase 2-3
│   │   ├── commands.h, commands.c
│   │   ├── t_string.c
│   │   ├── t_list.c
│   │   ├── t_set.c
│   │   ├── t_hash.c
│   │   ├── t_zset.c
│   │   └── README.md
│   │
│   ├── persistence/               # Phase 4
│   │   ├── rdb.h, rdb.c
│   │   ├── aof.h, aof.c
│   │   ├── rio.h, rio.c
│   │   └── README.md
│   │
│   ├── memory/                    # Phase 5
│   │   ├── zmalloc.h, zmalloc.c
│   │   └── README.md
│   │
│   ├── server.h                   # Main server structures
│   ├── server.c                   # Main server loop
│   └── main.c                     # Entry point
│
├── tests/
│   ├── unit/                      # Unit tests per module
│   │   ├── test_sds.c
│   │   ├── test_dict.c
│   │   ├── test_skiplist.c
│   │   └── ...
│   │
│   ├── integration/               # End-to-end tests
│   │   ├── test_basic_ops.c
│   │   ├── test_persistence.c
│   │   └── ...
│   │
│   ├── benchmarks/                # Performance tests
│   │   ├── bench_get_set.c
│   │   ├── bench_list_ops.c
│   │   └── compare_redis.sh
│   │
│   └── exercises/                 # Learning exercises
│       ├── ex1-extend-sds.md
│       ├── ex2-add-command.md
│       └── ...
│
├── examples/                      # Redis command scripts
│   ├── 01-basic-strings.txt
│   ├── 02-lists.txt
│   ├── 03-sets.txt
│   ├── 04-persistence.txt
│   └── ...
│
├── tools/
│   ├── visualizer/                # Bytecode visualizer
│   │   ├── show_rdb.py            # RDB file inspector
│   │   └── show_aof.py            # AOF file viewer
│   │
│   ├── debugger/                  # Step-through debugger
│   │   └── redis-gdb.py           # GDB helper scripts
│   │
│   └── profiler/                  # Performance profiler
│       └── compare.py             # Compare mini-redis vs Redis
│
└── Makefile
```

---

## 📅 Enhanced Phased Timeline with Historical Context

### **Phase 1: Event Loop & Networking** (Est. 4 commits, ~2,000 lines)

**Historical Context**: Redis 0.091-0.100 (March-April 2009) - Salvatore Sanfilippo's first working version

| Commit | Feature | ADR | Redis Ref | History | Lines | Learning Focus |
|--------|---------|-----|-----------|---------|-------|----------------|
| 1.1 | Event loop core (select) | ADR-001 | src/ae.c:1-300 | Redis 0.091 - First event loop | 300 | Reactor pattern, I/O multiplexing |
| 1.2 | TCP server socket | ADR-002 | src/anet.c:1-400 | Redis 0.100 - Networking basics | 400 | Non-blocking I/O, socket programming |
| 1.3 | RESP parser basics | ADR-003 | src/networking.c:500-900 | Redis 1.0 - Protocol solidified | 600 | Protocol design, parsing |
| 1.4 | Client management | ADR-004 | src/networking.c:1-500 | Redis 1.0 - Multi-client support | 700 | Buffering, client state |

**Checkpoint 1**: Implement a telnet-like client that can connect and send simple commands

---

### **Phase 2: Data Structures** (Est. 5 commits, ~3,000 lines)

**Historical Context**: Redis 1.0 (September 2009) - Core data structures established

| Commit | Feature | ADR | Redis Ref | History | Lines | Learning Focus |
|--------|---------|-----|-----------|---------|-------|----------------|
| 2.1 | SDS (Simple Dynamic Strings) | ADR-005 | src/sds.c | Redis 1.0 - Binary-safe strings | 400 | Memory efficiency, binary safety |
| 2.2 | Dict (hash table) | ADR-006 | src/dict.c:1-1500 | Redis 1.0 - Incremental rehashing | 800 | Hash tables, rehashing strategy |
| 2.3 | Linked list (adlist) | ADR-007 | src/adlist.c | Redis 1.0 - Generic lists | 300 | Generic programming in C |
| 2.4 | Skip list | ADR-008 | src/t_zset.c:500-1200 | Redis 1.0 - Sorted sets | 600 | Probabilistic data structures |
| 2.5 | Integer set | ADR-009 | src/intset.c | Redis 2.0 - Memory optimization | 300 | Compact encodings |

**Checkpoint 2**: Benchmark your dict implementation against Redis's

---

### **Phase 3: Object System & Basic Commands** (Est. 4 commits, ~2,500 lines)

**Historical Context**: Redis 1.0 (September 2009) - Object model & type system

| Commit | Feature | ADR | Redis Ref | History | Lines | Learning Focus |
|--------|---------|-----|-----------|---------|-------|----------------|
| 3.1 | Object system (robj) | ADR-010 | src/object.c:1-800 | Redis 1.0 - Polymorphic objects | 600 | Type systems in C, encoding |
| 3.2 | Database layer | ADR-011 | src/db.c:1-800 | Redis 1.0 - Key-value operations | 500 | Database abstraction |
| 3.3 | String commands | ADR-012 | src/t_string.c:1-600 | Redis 1.0 - GET, SET, INCR | 400 | Command implementation |
| 3.4 | Command dispatch | ADR-013 | src/server.c:call() | Redis 1.0 - Command routing | 400 | Dispatch tables, function pointers |

**Checkpoint 3**: Implement GET, SET, INCR, and test with real redis-cli

---

### **Phase 4: More Data Types** (Est. 3 commits, ~2,000 lines)

**Historical Context**: Redis 1.0-1.2 (September 2009 - March 2010)

| Commit | Feature | ADR | Redis Ref | History | Lines | Learning Focus |
|--------|---------|-----|-----------|---------|-------|----------------|
| 4.1 | List commands | ADR-014 | src/t_list.c | Redis 1.0 - LPUSH, RPUSH, etc. | 500 | List operations |
| 4.2 | Set commands | ADR-015 | src/t_set.c | Redis 1.0 - SADD, SREM, etc. | 400 | Set theory, hash-based sets |
| 4.3 | Hash commands | ADR-016 | src/t_hash.c | Redis 2.0 - HSET, HGET, etc. | 500 | Hash fields |
| 4.4 | Sorted set commands | ADR-017 | src/t_zset.c | Redis 1.0 - ZADD, ZRANGE, etc. | 700 | Skip lists, dual indexing |

**Checkpoint 4**: Implement a leaderboard using sorted sets

---

### **Phase 5: Persistence** (Est. 4 commits, ~1,500 lines)

**Historical Context**: Redis 1.0-1.1 (September 2009 - March 2010)

| Commit | Feature | ADR | Redis Ref | History | Lines | Learning Focus |
|--------|---------|-----|-----------|---------|-------|----------------|
| 5.1 | RDB save (SAVE) | ADR-018 | src/rdb.c:save | Redis 1.0 - Snapshots | 400 | Binary serialization |
| 5.2 | RDB background save (BGSAVE) | ADR-019 | src/rdb.c:bgsave | Redis 1.0 - fork() based | 300 | Process forking, COW |
| 5.3 | RDB load | ADR-020 | src/rdb.c:load | Redis 1.0 - Restoration | 400 | Deserialization, checksums |
| 5.4 | AOF basics | ADR-021 | src/aof.c | Redis 1.1 - Durability | 400 | Write-ahead logging |

**Checkpoint 5**: Save 1 million keys, measure performance

---

### **Phase 6: Expiration & Eviction** (Est. 3 commits, ~1,000 lines)

**Historical Context**: Redis 1.0-2.0 (2009-2010)

| Commit | Feature | ADR | Redis Ref | History | Lines | Learning Focus |
|--------|---------|-----|-----------|---------|-------|----------------|
| 6.1 | Expiration (EXPIRE, TTL) | ADR-022 | src/expire.c | Redis 1.0 - TTL support | 400 | Passive + active expiration |
| 6.2 | Memory management (zmalloc) | ADR-023 | src/zmalloc.c | Redis 1.0 - Memory tracking | 300 | Memory profiling |
| 6.3 | LRU eviction | ADR-024 | src/evict.c | Redis 1.3 - Eviction policies | 300 | Approximated LRU |

**Checkpoint 6**: Test memory limits and eviction behavior

---

## 📝 ADR Template

Each commit includes one of these:

```markdown
# ADR-XXX: [Decision Title]

**Status**: Accepted
**Date**: 2025-01-XX
**Commit**: [hash]
**Redis Reference**: [file:line]
**Related Docs**: [links]

---

## Context

What problem are we solving? What constraints exist?

[Detailed description of the problem space]

---

## Decision

What approach did we choose?

### Code Example

// Our mini-redis implementation
[code snippet with annotations]
```

---

## Rationale

### Why This Approach?

1. **Reason 1**: [Explanation]
2. **Reason 2**: [Explanation]
3. **Reason 3**: [Explanation]

### Alternatives Considered

**Alternative A**: [Description]
- ❌ **Why Rejected**: [Reason]

**Alternative B**: [Description]
- ❌ **Why Rejected**: [Reason]

---

## Redis Comparison

### What Redis Does

[Explanation + file references]

```c
// redis/src/[file].c (line XXX)
[relevant Redis code snippet]
```

### What We're Doing Differently

| Aspect | Redis | Mini-Redis | Why Different? |
|--------|-------|------------|----------------|
| [Aspect 1] | [Redis approach] | [Our approach] | [Reason] |
| [Aspect 2] | [Redis approach] | [Our approach] | [Reason] |

---

## Historical Evolution

### Redis 0.x (2009): [Original Approach]

[Description of early implementation]

### Redis 1.x (2009-2010): [Major Change]

[What changed and why]

### Redis 2.x+ (2010-2025): [Modern Approach]

[Current state and optimizations]

---

## Trade-offs

### Benefits

✅ **Benefit 1**: [Description]
✅ **Benefit 2**: [Description]
✅ **Benefit 3**: [Description]

### Limitations

❌ **Limitation 1**: [Description]
❌ **Limitation 2**: [Description]

---

## Learning Outcomes

After this commit, you should understand:

1. **[Concept 1]**: [What you should know]
2. **[Concept 2]**: [What you should know]
3. **[Concept 3]**: [What you should know]

---

## References

- **Redis Source**: `/home/user/redis/src/[file]:[lines]`
- **Documentation**: [URL]
- **Paper**: [Citation] (if applicable)
- **Commit**: `https://github.com/redis/redis/commit/[hash]`
- **Discussion**: [URL] (if applicable)

---

## Exercises

### Exercise 1: [Hands-on Task]

**Task**: [Description]
**Difficulty**: ⭐⭐☆☆☆
**Estimated Time**: 30 minutes
**Learning Goal**: Understand [concept]

**Hints**:
- Consider how Redis does this in [file:line]
- You'll need to modify [files]

### Exercise 2: [Extension Challenge]

**Task**: [Description]
**Difficulty**: ⭐⭐⭐⭐☆
**Estimated Time**: 2 hours

### Exercise 3: [Debugging Task]

**Task**: We've introduced a bug in [component]. Find and fix it.
**Bug Description**: [What breaks]
```

---

## 🎯 Learning Checkpoint Template

```markdown
# Phase X Checkpoint: [Phase Name]

## Self-Assessment Quiz

### Conceptual Understanding

**1. Question**: Why did we choose [design decision]?

<details>
<summary>Answer</summary>

[Expected answer]

**Reference**: ADR-XXX

</details>

**2. Question**: What are the trade-offs of [approach]?

<details>
<summary>Answer</summary>

[Expected answer]

</details>

[More questions...]

---

### Code Comprehension

**1. Question**: What does this code do?

c
[code snippet]


<details>
<summary>Answer</summary>

[Explanation]

</details>

---

## Hands-On Exercises

### Exercise 1: Extend the Feature

**Task**: Add support for [new feature]
**Difficulty**: ⭐⭐☆☆☆
**Estimated Time**: 30 minutes
**Learning Goal**: Understand [concept]

**Hints**:
- Consider how Redis does this in [file:line]
- You'll need to modify [files]

**Solution**: [Link to solution]

---

### Exercise 2: Debug the Code

**Task**: We've introduced a bug in [component]. Find and fix it.
**Difficulty**: ⭐⭐⭐☆☆
**Bug Description**: [What breaks]

**Steps**:
1. Run test: `make test-phase-X`
2. Identify the failing test
3. Use GDB to debug
4. Fix the bug
5. Verify with tests

---

## Comparative Analysis

### Mini-Redis vs Real Redis

| Aspect | Mini-Redis | Real Redis | Why Different? |
|--------|------------|------------|----------------|
| Lines of code | 500 | 5,000 | We skip error recovery, optimizations |
| Features | Basic | Full-featured | Learning focus |
| Performance | 10K ops/sec | 100K ops/sec | Single-threaded, no optimizations |

---

## Performance Benchmark

Run `make benchmark-phase-X` and compare results:

**Expectation**: [What should happen]
**Bottleneck**: [Where is it slow]
**Redis's Solution**: [How they optimize]

### Example Results

```
=== Benchmark Results ===
SET: 12,500 ops/sec (Redis: 85,000 ops/sec)
GET: 15,000 ops/sec (Redis: 90,000 ops/sec)
LPUSH: 10,000 ops/sec (Redis: 75,000 ops/sec)

Analysis:
- We're ~6-8x slower than Redis
- Main bottleneck: [Identified issue]
- Redis optimizes via: [Technique]
```

---

## Next Steps

Before moving to Phase X+1, ensure you can:

- [ ] Explain [concept] to someone else
- [ ] Modify the code to add [feature]
- [ ] Identify the performance bottleneck
- [ ] Read the equivalent Redis code comfortably
- [ ] Complete all exercises
- [ ] Pass all checkpoint tests

---

## Additional Resources

- **Redis Documentation**: [Link]
- **Relevant Blog Posts**: [Links]
- **Conference Talks**: [Links]
- **Related Papers**: [Citations]
```

---

## 🔧 Tools for Learning

### 1. RDB File Inspector

```bash
./tools/visualizer/show_rdb.py dump.rdb
# Shows:
# - Database selection
# - Key-value pairs
# - Encodings used
# - Expiration times
# - Checksum validation
```

### 2. AOF File Viewer

```bash
./tools/visualizer/show_aof.py appendonly.aof
# Shows:
# - RESP commands
# - Command timeline
# - Data type operations
```

### 3. Performance Profiler

```bash
./tools/profiler/compare.py --commands 100000 --clients 50
# Compares mini-redis vs Redis performance
# Shows bottlenecks, profiles CPU usage
```

### 4. GDB Helper Scripts

```bash
gdb ./mini-redis-server
source tools/debugger/redis-gdb.py

# Custom commands:
(gdb) print-robj obj       # Pretty-print Redis object
(gdb) print-dict dict      # Show dict contents
(gdb) print-client client  # Show client state
```

---

## 📚 Additional Documentation Files

### HISTORICAL_TIMELINE.md

Maps each commit to Redis's historical evolution:

```markdown
## Timeline: Mini-Redis Development ↔ Redis History

| Commit | Our Feature | Redis Version | Year | Historical Context |
|--------|-------------|---------------|------|-------------------|
| 1.1 | Event loop (select) | Redis 0.091 | 2009 | Salvatore's first working version |
| 1.2 | TCP server | Redis 0.100 | 2009 | Multi-client support |
| 2.1 | SDS | Redis 1.0 | 2009 | Binary-safe strings |
| 2.2 | Dict | Redis 1.0 | 2009 | Incremental rehashing innovation |
| 3.1 | Object system | Redis 1.0 | 2009 | Type polymorphism |
| 5.1 | RDB snapshots | Redis 1.0 | 2009 | COW-based persistence |
| 5.4 | AOF logging | Redis 1.1 | 2010 | Durability improvement |
| 6.3 | LRU eviction | Redis 1.3 | 2010 | Approximated LRU algorithm |

### Key Milestones

**2009-03**: Redis 0.091 - First public release
**2009-09**: Redis 1.0 - Stable release with core features
**2010-03**: Redis 1.2 - Virtual memory (later removed)
**2010-09**: Redis 2.0 - Replication, new data structures
**2012-08**: Redis 2.6 - Lua scripting
**2013-04**: Redis 2.8 - Partial resynchronization
**2015-04**: Redis 3.0 - Redis Cluster
**2016-05**: Redis 3.2 - GEO commands
**2017-07**: Redis 4.0 - Modules, PSYNC2
**2018-10**: Redis 5.0 - Streams, new eviction policies
**2020-05**: Redis 6.0 - Threaded I/O, ACLs
**2022-04**: Redis 7.0 - Redis Functions
**2024-10**: Redis 8.0 - Active-active multi-master (planned)
```

---

### REFERENCES.md

Links to all Redis code, docs, papers:

```markdown
## Redis Source References

### Core Architecture

- **Event Loop**: `/home/user/redis/src/ae.c` (511 lines)
  - Key functions: `aeProcessEvents()` (line 353), `aeMain()` (line 471)
- **Server Main**: `/home/user/redis/src/server.c` (7,801 lines)
  - `main()` at line 7455
  - `initServer()` at line 2794
  - `call()` at line 3500
- **Networking**: `/home/user/redis/src/networking.c` (5,208 lines)
  - RESP parsing at line 1500+

### Data Structures

- **SDS**: `/home/user/redis/src/sds.c` (1,560 lines)
- **Dict**: `/home/user/redis/src/dict.c` (2,346 lines)
  - Rehashing: `dictRehash()` at line 450
- **Skip List**: `/home/user/redis/src/t_zset.c`
  - `zslInsert()` at line 500

### Persistence

- **RDB**: `/home/user/redis/src/rdb.c` (4,190 lines)
  - `rdbSave()` at line 1200
  - `rdbLoad()` at line 2500
- **AOF**: `/home/user/redis/src/aof.c` (2,913 lines)

---

## Design Documents

- **Redis Protocol Specification (RESP)**: https://redis.io/docs/reference/protocol-spec/
- **Redis Persistence**: https://redis.io/docs/management/persistence/
- **Redis Internals**: https://redis.io/docs/reference/internals/

---

## Academic Papers

### Relevant to Redis

1. **"Skip Lists: A Probabilistic Alternative to Balanced Trees"**
   - Pugh, William (1990)
   - Communications of the ACM, 33(6):668-676
   - Relevance: Used in sorted sets

2. **"Hash Functions for Hash Table Lookup"**
   - Jenkins, Bob (1997)
   - Dr. Dobb's Journal
   - Relevance: Hash function in dict.c

3. **"The Design and Implementation of a Log-Structured File System"**
   - Rosenblum & Ousterhout (1991)
   - Relevance: AOF append-only logging

4. **"Implementing Fault-Tolerant Services Using the State Machine Approach"**
   - Schneider, Fred (1990)
   - Relevance: Replication model

---

## Conference Talks

1. **"Redis Persistence Demystified"** - Salvatore Sanfilippo (RedisConf 2013)
2. **"Redis Cluster"** - Salvatore Sanfilippo (RedisConf 2015)
3. **"Inside Redis: A Deep Dive"** - Salvatore Sanfilippo (Strangeloop 2012)

---

## Blog Posts by Salvatore Sanfilippo

1. **"Redis Data Structures"** (2009)
2. **"Redis Persistence"** (2010)
3. **"Redis Virtual Memory: The Story and The Code"** (2010)
4. **"Redis Cluster Specification"** (2013)
```

---

## 🎓 Commit Message Format

```
[Phase X.Y] Title - Historical Context

Brief description of what this commit implements.

Redis Reference: src/[file].c:[lines]
Historical Note: This mirrors Redis [version]'s [feature]

Design Decisions:
- Decision 1: [rationale]
- Decision 2: [rationale]

Trade-offs:
- We simplified [X] because [Y]
- We kept [A] to preserve [B]

Learning Outcomes:
1. Understand [concept]
2. See how [feature] works
3. Compare [approach A] vs [approach B]

See docs/adrs/ADR-XXX.md for full decision record.

Testing:
- Unit tests: tests/unit/test_[component].c
- Integration: tests/integration/test_[feature].c
- Benchmarks: tests/benchmarks/bench_[operation].c
```

---

## ✅ What's New in This Approach?

| Enhancement | Benefit |
|-------------|---------|
| **Architecture Decision Records** | Understand **why**, not just **what** |
| **Historical Timeline** | See Redis's evolution mapped to our code |
| **Learning Checkpoints** | Active learning, not passive reading |
| **Comparative Analysis** | Explicit mini vs real Redis differences |
| **Interactive Tools** | Visualize execution, don't just read code |
| **Design Doc References** | Learn the reasoning behind architecture |
| **Performance Benchmarks** | Understand optimization trade-offs |
| **Hands-on Exercises** | Apply knowledge, extend the code |
| **Debugging Challenges** | Learn by fixing intentional bugs |
| **GDB Helper Scripts** | Debug like a Redis developer |

---

## 🚀 Proposed First Commit

**Commit 1.1: Event Loop Foundation (select-based)**

Will include:

✅ Project structure
✅ ADR-001: Event Loop Design Decisions
✅ Comparison with Redis's ae.c
✅ Historical note: Redis 0.091 event loop
✅ Working code (300 lines)
✅ Unit tests
✅ README with learning guide
✅ Benchmark comparing to Redis

**Estimated time**: 2-3 hours of work, lifetime of learning value

---

## 🎯 Is This Approach Comprehensive Enough?

This framework provides:

1. **Deep Technical Understanding**: ADRs explain **why** decisions were made
2. **Historical Context**: See **when** and **why** Redis evolved
3. **Hands-On Learning**: Exercises and debugging challenges
4. **Performance Awareness**: Benchmarks show trade-offs
5. **Code Quality**: Each commit is tested and documented
6. **Incremental Progress**: Atomic, well-documented commits
7. **Comparative Learning**: Constantly compare to real Redis
8. **Tool Support**: Visualizers, debuggers, profilers

---

## Ready to Start Building? 🚀

Next step: Create the initial project structure and implement **Phase 1, Commit 1.1** - the event loop foundation!

**Learning Goal for Commit 1.1**:
- Understand the **Reactor pattern**
- Learn **I/O multiplexing** with select/epoll
- See how Redis achieves **single-threaded concurrency**
- Compare **event-driven vs thread-based** architectures

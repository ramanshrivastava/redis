# Mini-Redis: Learn by Building Redis from Scratch

> **A historically-grounded, reasoning-based learning framework for understanding Redis internals**

---

## 🎯 What is This Project?

This is **not** just another "build Redis in X days" tutorial. This is a comprehensive learning framework that helps you:

1. **Understand** Redis architecture from first principles
2. **Build** a working Redis implementation from scratch (~10,000 LOC)
3. **Learn** why design decisions were made, not just how
4. **Compare** your implementation to real Redis at each step
5. **Master** systems programming concepts (event loops, data structures, persistence, etc.)

---

## 🚀 Why Build Mini-Redis?

Building Redis from scratch teaches you:

| Concept | What You'll Learn |
|---------|-------------------|
| **Network Programming** | Non-blocking I/O, event loops, TCP sockets |
| **Data Structures** | Hash tables, skip lists, dynamic strings, linked lists |
| **Protocol Design** | RESP (REdis Serialization Protocol) |
| **Persistence** | Snapshots (RDB), write-ahead logging (AOF), fork() |
| **Memory Management** | Reference counting, memory tracking, encoding optimization |
| **Systems Design** | Single-threaded concurrency, incremental operations |
| **Performance** | Benchmarking, profiling, optimization trade-offs |

---

## 📚 Project Documentation

| Document | Purpose |
|----------|---------|
| **[MINI_REDIS_DESIGN_GUIDE.md](MINI_REDIS_DESIGN_GUIDE.md)** | Technical design guide (components, LOC estimates, roadmap) |
| **[MINI_REDIS_ENHANCED_LEARNING_FRAMEWORK.md](MINI_REDIS_ENHANCED_LEARNING_FRAMEWORK.md)** | Learning framework (ADRs, checkpoints, exercises) |
| **[HISTORICAL_TIMELINE.md](HISTORICAL_TIMELINE.md)** | Maps commits to Redis history (2009-2025) |

---

## 🗺️ Learning Roadmap

### **Phase 1: Event Loop & Networking** (~2,000 lines, Week 1-2)

**Goal**: Single-client server with basic GET/SET

**Commits**:
1. Event loop core (select/epoll) - Redis 0.091 (2009-03)
2. TCP server socket - Redis 0.100 (2009-04)
3. RESP parser - Redis 1.0 (2009-09)
4. Client management - Redis 1.0 (2009-09)

**Learning Outcomes**:
- Understand the **Reactor pattern**
- Master **non-blocking I/O** and **I/O multiplexing**
- Parse **RESP protocol** (REdis Serialization Protocol)
- Handle **multiple clients** in single thread

**Test**: `SET key value`, `GET key` → Returns value

---

### **Phase 2: Data Structures** (~3,000 lines, Week 2-3)

**Goal**: Foundation data structures

**Commits**:
1. SDS (Simple Dynamic Strings) - Redis 1.0
2. Dict (hash table with incremental rehashing) - Redis 1.0
3. Linked list (adlist) - Redis 1.0
4. Skip list (for sorted sets) - Redis 1.0
5. Integer set (memory optimization) - Redis 2.0

**Learning Outcomes**:
- Implement **binary-safe strings** with O(1) length
- Build **hash table with incremental rehashing**
- Understand **skip lists** (probabilistic alternative to trees)
- Optimize memory with **compact encodings**

**Test**: Unit tests for each data structure

---

### **Phase 3: Object System & Commands** (~2,500 lines, Week 3-4)

**Goal**: Redis object model and basic commands

**Commits**:
1. Object system (robj) - Redis 1.0
2. Database layer - Redis 1.0
3. String commands (GET, SET, INCR) - Redis 1.0
4. Command dispatch table - Redis 1.0

**Learning Outcomes**:
- Build **polymorphic object system** in C
- Implement **reference counting**
- Create **command dispatch** mechanism
- Understand **encoding-based optimization**

**Test**: GET, SET, INCR work with real redis-cli

---

### **Phase 4: More Data Types** (~2,000 lines, Week 4-5)

**Goal**: Lists, Sets, Hashes, Sorted Sets

**Commits**:
1. List commands (LPUSH, RPUSH, LRANGE) - Redis 1.0
2. Set commands (SADD, SISMEMBER) - Redis 1.0
3. Hash commands (HSET, HGET) - Redis 2.0
4. Sorted set commands (ZADD, ZRANGE) - Redis 1.0

**Learning Outcomes**:
- Implement **5 core data types**
- Understand **use cases** for each type
- See how **encoding changes** based on size

**Test**: Build a leaderboard using sorted sets

---

### **Phase 5: Persistence** (~1,500 lines, Week 5-6)

**Goal**: RDB snapshots and AOF logging

**Commits**:
1. RDB save (blocking) - Redis 1.0
2. RDB background save (fork-based) - Redis 1.0
3. RDB load - Redis 1.0
4. AOF basics - Redis 1.1 (2010-03)

**Learning Outcomes**:
- Implement **binary serialization**
- Use **fork() for non-blocking save**
- Understand **Copy-on-Write (COW)**
- Compare **RDB vs AOF** trade-offs

**Test**: Save 1M keys, restart, verify recovery

---

### **Phase 6: Expiration & Eviction** (~1,000 lines, Week 6-7)

**Goal**: TTL and memory limits

**Commits**:
1. Expiration (EXPIRE, TTL) - Redis 1.0
2. Memory management (zmalloc) - Redis 1.0
3. LRU eviction - Redis 1.3 (2010-07)

**Learning Outcomes**:
- Implement **passive + active expiration**
- Track **memory usage**
- Build **approximated LRU eviction**

**Test**: Keys expire correctly, eviction at maxmemory

---

## 🏗️ Project Structure

```
mini-redis/
├── docs/
│   ├── adrs/                  # Architecture Decision Records
│   ├── comparisons/           # Mini vs Real Redis
│   ├── diagrams/              # Architecture diagrams
│   ├── checkpoints/           # Learning checkpoints
│   └── references/            # Redis references
│
├── src/
│   ├── ae/                    # Event loop
│   ├── networking/            # RESP, client management
│   ├── datastructures/        # sds, dict, list, skiplist
│   ├── object/                # Object system
│   ├── db/                    # Database operations
│   ├── commands/              # Command implementations
│   ├── persistence/           # RDB, AOF
│   ├── memory/                # zmalloc
│   └── server.c, main.c       # Main server
│
├── tests/
│   ├── unit/                  # Unit tests
│   ├── integration/           # Integration tests
│   ├── benchmarks/            # Performance tests
│   └── exercises/             # Learning exercises
│
├── tools/
│   ├── visualizer/            # RDB/AOF inspector
│   ├── debugger/              # GDB helpers
│   └── profiler/              # Performance comparison
│
└── Makefile
```

---

## 📖 Learning Methodology

### **1. Architecture Decision Records (ADRs)**

Each commit includes an ADR explaining:
- **Context**: What problem are we solving?
- **Decision**: What approach did we choose?
- **Rationale**: Why this over alternatives?
- **Trade-offs**: What did we gain/lose?
- **Redis Reference**: How does real Redis do it?
- **Historical Context**: When/why was this added?

**Example**: [ADR-006: Dict Incremental Rehashing](docs/adrs/006-dict-rehashing.md)

---

### **2. Learning Checkpoints**

After each phase:
- **Self-Assessment Quiz**: Test understanding
- **Hands-On Exercise**: Extend the feature
- **Debugging Challenge**: Fix intentional bugs
- **Code Reading**: Study real Redis code
- **Performance Benchmark**: Measure and compare

**Example**: [Phase 2 Checkpoint](docs/checkpoints/phase2-checkpoint.md)

---

### **3. Comparative Analysis**

Side-by-side comparison documents:

| Component | Mini-Redis | Real Redis | Why Different? |
|-----------|------------|------------|----------------|
| Event loop | ~500 LOC | ~1,300 LOC | No hooks, single backend |
| Dict | ~800 LOC | ~2,346 LOC | No stats, simpler rehashing |
| Object system | ~600 LOC | ~1,808 LOC | No LFU, fewer encodings |

**Example**: [Event Loop Comparison](docs/comparisons/event-loop-comparison.md)

---

### **4. Historical Context**

Every commit maps to Redis history:

| Our Commit | Redis Version | Year | Historical Context |
|------------|---------------|------|-------------------|
| 1.1 | 0.091 | 2009 | Salvatore's first event loop |
| 2.2 | 1.0 | 2009 | Incremental rehashing innovation |
| 5.2 | 1.0 | 2009 | COW-based persistence |

See [HISTORICAL_TIMELINE.md](HISTORICAL_TIMELINE.md) for full timeline.

---

## 🔧 Tools & Utilities

### **RDB Inspector**

```bash
./tools/visualizer/show_rdb.py dump.rdb
# Output:
# DB 0:
#   key1 (string): "value1" [expires: 1234567890]
#   mylist (list): [1, 2, 3]
#   myset (set): {a, b, c}
```

### **Performance Profiler**

```bash
./tools/profiler/compare.py --commands 100000
# Output:
# Mini-Redis: 15,000 SET/sec, 18,000 GET/sec
# Redis:      85,000 SET/sec, 90,000 GET/sec
# Ratio:      5.7x slower (expected for MVP)
```

### **GDB Helper Scripts**

```bash
gdb ./mini-redis-server
(gdb) source tools/debugger/redis-gdb.py
(gdb) print-robj obj      # Pretty-print Redis object
(gdb) print-dict dict     # Show dict contents
```

---

## 🎓 How to Use This Project

### **For Self-Learners**

1. Read [MINI_REDIS_DESIGN_GUIDE.md](MINI_REDIS_DESIGN_GUIDE.md) to understand architecture
2. Follow commits in order (1.1 → 1.2 → ...)
3. Read ADR before implementing each feature
4. Compare your code to real Redis
5. Complete checkpoint exercises
6. Benchmark and profile

### **For Study Groups**

1. Assign phases to different members
2. Present ADRs to the group
3. Code review each other's implementations
4. Discuss trade-offs and alternatives
5. Compete on benchmarks

### **For University Courses**

1. Use as semester project (distributed systems, OS, databases)
2. Each phase = 1-2 weeks of assignments
3. Checkpoints = quiz material
4. Final project = extend mini-redis with new feature

---

## 📊 Expected Performance

| Metric | Mini-Redis (MVP) | Redis (Optimized) | Ratio |
|--------|------------------|-------------------|-------|
| **GET/SET** | 15,000 ops/sec | 85,000 ops/sec | ~5-6x |
| **LPUSH** | 10,000 ops/sec | 75,000 ops/sec | ~7-8x |
| **Latency (GET)** | 1-5ms | <1ms | Acceptable |
| **Memory overhead** | ~80 bytes/key | ~40 bytes/key | MVP uses simpler structures |

**Why slower?**
- No I/O threading (single-threaded)
- No pipelining optimization
- Simpler data structures
- Focus on clarity, not performance

**Goal**: Understand **why** Redis is fast, not match its speed.

---

## ⚠️ What Mini-Redis Doesn't Include

To keep the project focused, we skip:

| Feature | Why Skipped |
|---------|-------------|
| **Replication** | Complex, needs 2+ servers |
| **Clustering** | Distributed consensus (advanced) |
| **Pub/Sub** | Simpler to add later |
| **Lua Scripting** | Requires embedding Lua |
| **Modules API** | Advanced C API |
| **Multi-threading** | Single-threaded is simpler |
| **Streams** | Complex data type (Redis 5.0) |
| **Transactions (MULTI)** | Can add in Phase 7+ |

These can be added after mastering the core!

---

## 🧪 Testing Strategy

### **Unit Tests**

```bash
make test-unit
# Tests: sds, dict, skiplist, intset, object, rdb, aof
```

### **Integration Tests**

```bash
make test-integration
# Tests: GET/SET, Lists, Sets, Hashes, Sorted Sets, Persistence
```

### **Benchmarks**

```bash
make benchmark
# Compares mini-redis vs Redis
```

### **Exercises**

```bash
# Phase 2 Exercise: Add sdsrange() function
# Phase 4 Exercise: Implement LRANGE with negative indices
# Phase 5 Exercise: Add RDB compression
```

---

## 📚 Recommended Reading

### **Before Starting**

1. **"Redis in Action"** - Carlson, Josiah (2013)
   - Understand Redis use cases
2. **"C Programming Language"** - Kernighan & Ritchie
   - Master C basics
3. **"Beej's Guide to Network Programming"**
   - TCP sockets, non-blocking I/O

### **During Development**

1. **"UNIX Network Programming"** - Stevens
   - select/epoll, socket options
2. **"The Art of Computer Programming Vol 3"** - Knuth
   - Skip lists, hash tables
3. **Redis Source Code** - Read alongside
   - `/home/user/redis/src/`

### **Papers**

1. **"Skip Lists: A Probabilistic Alternative to Balanced Trees"** - Pugh (1990)
2. **"The Design and Implementation of a Log-Structured File System"** - Rosenblum (1991)
3. **"Implementing Fault-Tolerant Services Using the State Machine Approach"** - Schneider (1990)

---

## 🤝 Contributing

This is a learning project. Contributions welcome:

1. **ADRs**: Add more architectural decision records
2. **Exercises**: Create hands-on exercises
3. **Comparisons**: Document mini-redis vs Redis differences
4. **Diagrams**: Visualize architecture
5. **Bug Fixes**: Fix issues in mini-redis
6. **Optimizations**: Add performance improvements (with explanations)

---

## 📜 License

This project is for educational purposes. Redis is BSD licensed. Mini-Redis is also BSD licensed.

---

## 🙏 Acknowledgments

- **Salvatore Sanfilippo (antirez)**: Creator of Redis
- **Redis Community**: For excellent documentation
- **CPython Project**: Inspiration for this learning framework

---

## 🚀 Ready to Start?

1. Read [MINI_REDIS_DESIGN_GUIDE.md](MINI_REDIS_DESIGN_GUIDE.md)
2. Review [HISTORICAL_TIMELINE.md](HISTORICAL_TIMELINE.md)
3. Check out [MINI_REDIS_ENHANCED_LEARNING_FRAMEWORK.md](MINI_REDIS_ENHANCED_LEARNING_FRAMEWORK.md)
4. Start with **Phase 1, Commit 1.1** - Event Loop Foundation

**First Commit**: Implement a basic event loop using `select()` or `epoll()`, following Redis 0.091's design.

---

## 📧 Questions?

- Read the ADRs
- Study the checkpoints
- Compare to real Redis source
- Experiment and break things
- Learn by doing!

**Happy Learning!** 🎓🚀

---

*"The best way to understand a system is to build it from scratch."*

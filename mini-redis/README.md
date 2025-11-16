# Mini-Redis: Learning Redis from Scratch

> A reasoning-based, historically-grounded approach to understanding Redis internals by building a simplified version from scratch.

**Based on Redis codebase analysis • Designed for deep learning • Not for production use**

---

## 🎯 Project Goals

This project helps you:

✅ **Understand Redis internals** by implementing core components
✅ **Learn systems programming** (event loops, non-blocking I/O, data structures)
✅ **Trace Redis evolution** from 2009 to present
✅ **Make informed design decisions** through Architecture Decision Records
✅ **Build incrementally** with atomic, well-documented commits

**Not a goal:** Production-ready Redis replacement (use real Redis for that!)

---

## 📚 Documentation

| Document | Purpose |
|----------|---------|
| [LEARNING_GUIDE.md](../MINI_REDIS_LEARNING_GUIDE.md) | Complete implementation roadmap |
| [HISTORICAL_TIMELINE.md](../HISTORICAL_TIMELINE.md) | Redis evolution from 2009 to today |
| [docs/adrs/](docs/adrs/) | Architecture Decision Records |
| [docs/checkpoints/](docs/checkpoints/) | Learning checkpoints per phase |
| [docs/comparisons/](docs/comparisons/) | Mini-Redis vs Real Redis |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Client Connections                    │
└───────────────────────┬─────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  NETWORKING LAYER (ae.c, networking.c)                  │
│  • Event loop (epoll)                                   │
│  • Non-blocking I/O                                     │
│  • Client management                                    │
└───────────────────────┬─────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  PROTOCOL LAYER (RESP parser)                           │
│  • Parse RESP format                                    │
│  • Command extraction                                   │
│  • Response formatting                                  │
└───────────────────────┬─────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  COMMAND LAYER (commands.c)                             │
│  • Command dispatch                                     │
│  • Argument validation                                  │
│  • Error handling                                       │
└───────────────────────┬─────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  DATA LAYER (db.c, object.c)                            │
│  • Key-value store (dict.c)                             │
│  • Object system                                        │
│  • Expiration handling                                  │
└───────────────────────┬─────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  DATA STRUCTURES                                        │
│  • String (SDS)                                         │
│  • Hash (dict)                                          │
│  • List (adlist)                                        │
└───────────────────────┬─────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  PERSISTENCE LAYER (rdb.c)                              │
│  • RDB save/load                                        │
│  • Background save (fork)                               │
└─────────────────────────────────────────────────────────┘
```

---

## 📊 What We're Building

### Comparison: Real Redis vs Mini-Redis

| Aspect | Real Redis | Mini-Redis | Why Different? |
|--------|-----------|------------|----------------|
| **Lines of Code** | ~180,000 | ~3,000-5,000 | Learning-focused |
| **Data Types** | 10+ types | 3 types (String, List, Hash) | Core concepts |
| **Commands** | 200+ | ~30 | Essential operations |
| **Persistence** | RDB + AOF | RDB only | Simplicity |
| **Clustering** | Yes | No | Advanced topic |
| **Modules** | Yes | No | Advanced topic |
| **Performance** | 100k req/s | 10k req/s | Learning, not production |

### What We Keep

✅ Single-threaded event loop
✅ Non-blocking I/O (epoll)
✅ RESP protocol
✅ Core data structures
✅ RDB persistence
✅ Reference counting

### What We Simplify

❌ No AOF (only RDB)
❌ No replication
❌ No clustering
❌ No pub/sub (initially)
❌ No modules
❌ No Lua scripting
❌ Linux-only (no BSD/macOS initially)

---

## 🚀 Quick Start

### Prerequisites

```bash
# Ubuntu/Debian
sudo apt-get install build-essential

# Verify
gcc --version
make --version
```

### Build

```bash
cd mini-redis

# Build everything
make

# Or build specific components
make mini-redis-server
make mini-redis-cli
```

### Run

**Terminal 1: Start server**
```bash
./mini-redis-server

# Or with custom port
./mini-redis-server --port 6380
```

**Terminal 2: Connect with client**
```bash
./mini-redis-cli

# Or use telnet
telnet localhost 6379
```

### Test

```bash
# Unit tests
make test

# Integration tests
make test-integration

# Benchmarks
make benchmark
```

---

## 📅 Learning Path

### Phase 1: Foundation (Week 1, ~800 lines)

**Goal:** Basic server that accepts connections and responds to PING

| Commit | Feature | Lines | Status |
|--------|---------|-------|--------|
| 1.1 | SDS (Simple Dynamic Strings) | 200 | ⬜ |
| 1.2 | Event loop (ae.c) | 200 | ⬜ |
| 1.3 | Networking basics | 200 | ⬜ |
| 1.4 | RESP parser | 200 | ⬜ |

**Checkpoint:** [Phase 1 Checkpoint](docs/checkpoints/phase1-checkpoint.md)

---

### Phase 2: Core Data Structures (Week 2, ~1000 lines)

**Goal:** Implement GET and SET commands

| Commit | Feature | Lines | Status |
|--------|---------|-------|--------|
| 2.1 | Hash table (dict.c) | 400 | ⬜ |
| 2.2 | Redis object system | 200 | ⬜ |
| 2.3 | Database & key space | 200 | ⬜ |
| 2.4 | String commands (GET/SET) | 200 | ⬜ |

**Checkpoint:** [Phase 2 Checkpoint](docs/checkpoints/phase2-checkpoint.md)

---

### Phase 3: More Commands (Week 3, ~800 lines)

**Goal:** Full List and Hash support

| Commit | Feature | Lines | Status |
|--------|---------|-------|--------|
| 3.1 | Linked list (adlist.c) | 150 | ⬜ |
| 3.2 | List commands (LPUSH/RPUSH/LPOP/RPOP) | 250 | ⬜ |
| 3.3 | Hash commands (HSET/HGET/HDEL) | 250 | ⬜ |
| 3.4 | Utility commands (DEL/EXISTS/KEYS) | 150 | ⬜ |

**Checkpoint:** [Phase 3 Checkpoint](docs/checkpoints/phase3-checkpoint.md)

---

### Phase 4: Persistence (Week 4, ~700 lines)

**Goal:** Save and restore data across restarts

| Commit | Feature | Lines | Status |
|--------|---------|-------|--------|
| 4.1 | RDB save format | 300 | ⬜ |
| 4.2 | RDB load | 250 | ⬜ |
| 4.3 | Background save (fork) | 150 | ⬜ |

**Checkpoint:** [Phase 4 Checkpoint](docs/checkpoints/phase4-checkpoint.md)

---

### Phase 5: Advanced Features (Week 5+, ~700 lines)

**Goal:** Production-like features

| Commit | Feature | Lines | Status |
|--------|---------|-------|--------|
| 5.1 | Expiration (TTL) | 200 | ⬜ |
| 5.2 | LRU eviction | 200 | ⬜ |
| 5.3 | Pipelining | 150 | ⬜ |
| 5.4 | Pub/Sub basics | 150 | ⬜ |

---

## 🎓 Learning Resources

### Architecture Decision Records

Each major design decision has a detailed ADR:

- [ADR-001: Event Loop Design](docs/adrs/001-event-loop-design.md)
- [ADR-002: Simple Dynamic Strings](docs/adrs/002-sds-simple-dynamic-strings.md)
- [ADR-003: Hash Table Implementation](docs/adrs/003-dict-hash-table.md)
- [ADR-004: RESP Protocol Parsing](docs/adrs/004-resp-protocol.md)
- [More ADRs...](docs/adrs/)

### Historical Context

Understand *why* Redis is designed this way:

- [Historical Timeline](../HISTORICAL_TIMELINE.md) - Redis evolution from 2009
- [Design Philosophy](docs/references/design-philosophy.md)
- [Antirez's Blog Posts](docs/references/antirez-blog.md)

### Hands-On Exercises

Each phase includes exercises:

1. **Guided exercises** - Step-by-step implementation
2. **Debug challenges** - Find and fix bugs
3. **Performance tasks** - Optimize hot paths
4. **Extension projects** - Add new features

---

## 🔧 Development Workflow

### 1. Read the ADR

Before coding, read the relevant Architecture Decision Record:

```bash
# Starting Phase 1, Commit 1.1
cat docs/adrs/002-sds-simple-dynamic-strings.md
```

**Understand:**
- What problem are we solving?
- What approach did we choose?
- What are the trade-offs?
- How does Redis do it?

---

### 2. Implement

Follow the commit-by-commit approach:

```bash
# Create feature branch
git checkout -b phase1/sds-implementation

# Implement SDS
vim src/sds.c
vim src/sds.h

# Build
make

# Test
make test-sds
```

---

### 3. Test

Each component has tests:

```bash
# Unit tests
./tests/unit/test_sds

# Integration tests
./tests/integration/test_string_commands.tcl

# Benchmarks
./mini-redis-benchmark -t set,get -n 10000
```

---

### 4. Compare with Redis

Read the real Redis implementation:

```bash
# Our implementation
cat src/sds.c                # ~300 lines

# Real Redis
cat /home/user/redis/src/sds.c  # ~1560 lines

# What's different?
diff -u src/sds.c /home/user/redis/src/sds.c
```

---

### 5. Document Learning

Update the checkpoint:

```markdown
# What I learned
- SDS uses flexible array member for single allocation
- O(1) length is critical for performance
- Binary safety requires explicit length tracking

# Challenges faced
- Understanding pointer arithmetic for header
- Growth strategy for concatenation

# Performance results
- 10x faster than naive C string concatenation
```

---

### 6. Commit

Use descriptive commit messages:

```bash
git add src/sds.c src/sds.h tests/unit/test_sds.c
git commit -m "[Phase 1.1] Implement Simple Dynamic Strings (SDS)

Implements Redis's core string type with:
- O(1) length operation
- Binary safety (can store '\0')
- Buffer overflow protection
- Efficient growth strategy

Redis Reference: /home/user/redis/src/sds.c
Historical Note: Original design from Redis 0.100 (2009)

Design Decisions:
- Single header type (vs Redis 4.0's five types)
- Doubling growth strategy up to 1MB
- __attribute__((packed)) for memory efficiency

Trade-offs:
- Simplified: One header size for learning clarity
- Kept: Core benefits (O(1), binary-safe, safe)

Learning Outcomes:
1. Flexible array members in C
2. Pointer arithmetic for metadata
3. Growth strategies for dynamic data

See docs/adrs/002-sds-simple-dynamic-strings.md for full rationale.
"
```

---

## 📁 Project Structure

```
mini-redis/
├── README.md                    # This file
├── Makefile                     # Build system
│
├── docs/
│   ├── adrs/                   # Architecture Decision Records
│   │   ├── 001-event-loop.md
│   │   ├── 002-sds.md
│   │   └── ...
│   ├── checkpoints/            # Learning checkpoints
│   │   ├── phase1-checkpoint.md
│   │   └── ...
│   ├── comparisons/            # Mini vs Real Redis
│   │   ├── performance.md
│   │   └── ...
│   └── references/             # External docs
│       ├── resp-spec.md
│       └── ...
│
├── src/
│   ├── server.c                # Main server (300 lines)
│   ├── server.h                # Server structures
│   ├── ae.c                    # Event loop (200 lines)
│   ├── ae.h
│   ├── networking.c            # Client I/O (300 lines)
│   ├── sds.c                   # Strings (300 lines)
│   ├── dict.c                  # Hash table (400 lines)
│   ├── adlist.c                # Linked list (150 lines)
│   ├── object.c                # Object system (200 lines)
│   ├── db.c                    # Database (300 lines)
│   ├── rdb.c                   # Persistence (500 lines)
│   ├── commands.c              # Command table (200 lines)
│   ├── t_string.c              # String commands (200 lines)
│   ├── t_list.c                # List commands (250 lines)
│   └── t_hash.c                # Hash commands (250 lines)
│
├── tests/
│   ├── unit/                   # Unit tests (C)
│   │   ├── test_sds.c
│   │   ├── test_dict.c
│   │   └── ...
│   ├── integration/            # Integration tests (Tcl)
│   │   ├── test_string.tcl
│   │   └── ...
│   └── benchmarks/
│       └── benchmark.c
│
├── examples/
│   ├── 01-ping.txt
│   ├── 02-set-get.txt
│   └── ...
│
└── tools/
    ├── mini-redis-cli.c        # Simple CLI client
    └── resp-parser.py          # RESP protocol viewer
```

---

## 🧪 Testing

### Unit Tests

```bash
# Test individual components
make test-sds       # Test SDS
make test-dict      # Test hash table
make test-ae        # Test event loop

# All unit tests
make test-unit
```

### Integration Tests

```bash
# Test commands end-to-end
make test-integration

# Specific test file
./tests/integration/test_string.tcl
```

### Benchmarks

```bash
# Run benchmarks
make benchmark

# Compare with Redis
redis-benchmark -t ping,set,get -n 10000 -q
./mini-redis-benchmark -t ping,set,get -n 10000 -q
```

---

## 🐛 Debugging

### Common Issues

**Server won't start:**
```bash
# Check if port is in use
lsof -i :6379

# Kill previous instance
killall mini-redis-server

# Use different port
./mini-redis-server --port 6380
```

**Memory leaks:**
```bash
# Run with Valgrind
valgrind --leak-check=full ./mini-redis-server

# Or use AddressSanitizer
make clean
CFLAGS="-fsanitize=address -g" make
./mini-redis-server
```

**Protocol errors:**
```bash
# Enable verbose logging
./mini-redis-server --loglevel debug

# Capture packets
tcpdump -i lo -A port 6379

# Test with raw bytes
echo -e '*1\r\n$4\r\nPING\r\n' | nc localhost 6379
```

---

## 📊 Performance Expectations

### Latency

| Operation | Mini-Redis | Real Redis | Notes |
|-----------|-----------|------------|-------|
| PING | ~0.1-1 ms | ~0.05 ms | 2-20x slower |
| GET | ~0.2-2 ms | ~0.1 ms | Acceptable |
| SET | ~0.3-3 ms | ~0.15 ms | Learning focus |

### Throughput

| Operation | Mini-Redis | Real Redis | Notes |
|-----------|-----------|------------|-------|
| PING | ~10k req/s | ~100k req/s | 10x slower |
| GET | ~8k req/s | ~80k req/s | Expected |
| SET | ~5k req/s | ~70k req/s | Single-threaded |

**Key Point:** We're slower, but that's OK! Focus is understanding, not production performance.

---

## 🎯 Learning Objectives

By the end of this project, you should be able to:

### Systems Programming

✅ Implement event-driven I/O with epoll
✅ Write non-blocking network servers
✅ Design efficient data structures
✅ Manage memory manually (malloc/free)
✅ Use process forking for background tasks

### Redis Internals

✅ Explain Redis architecture
✅ Understand why Redis is fast
✅ Read Redis source code fluently
✅ Implement new Redis commands
✅ Debug Redis issues

### Design Thinking

✅ Make informed trade-offs
✅ Compare alternatives systematically
✅ Understand historical evolution
✅ Apply patterns to new problems

---

## 📚 Additional Resources

### Redis Source Code

All references are to: `/home/user/redis/`

**Key Files to Study:**
- `src/ae.c` - Event loop (511 lines)
- `src/sds.c` - Strings (1560 lines)
- `src/dict.c` - Hash table (2346 lines)
- `src/server.c` - Main server (7801 lines)
- `src/networking.c` - Networking (5208 lines)

### External Documentation

- [Redis Documentation](https://redis.io/documentation)
- [Redis Protocol Spec](https://redis.io/docs/reference/protocol-spec/)
- [Redis Internals](https://redis.io/docs/reference/internals/)
- [Antirez's Blog](http://antirez.com/)

### Books

- **"Redis in Action"** - Josiah Carlson
- **"Unix Network Programming"** - W. Richard Stevens
- **"The Linux Programming Interface"** - Michael Kerrisk

---

## 🤝 Contributing

This is a learning project, but contributions are welcome!

**Ways to contribute:**

1. **Improve documentation** - Clearer explanations, more examples
2. **Add exercises** - New challenges for learners
3. **Fix bugs** - Issues in implementation
4. **Add ADRs** - Document more design decisions
5. **Performance tips** - Optimization insights

**Process:**

```bash
# Fork and clone
git clone https://github.com/yourusername/mini-redis.git

# Create feature branch
git checkout -b improve-sds-adr

# Make changes
vim docs/adrs/002-sds-simple-dynamic-strings.md

# Commit
git commit -m "Improve SDS ADR with more examples"

# Push and create PR
git push origin improve-sds-adr
```

---

## 📝 License

This is an educational project. Code structure inspired by Redis (BSD licensed).

See LICENSE file for details.

---

## 🙏 Acknowledgments

- **Salvatore Sanfilippo (antirez)** - Creator of Redis
- **Redis Community** - For amazing documentation
- **All contributors** - To Redis and this learning project

---

## 🚀 Get Started

Ready to begin your Redis learning journey?

```bash
# 1. Read the learning guide
cat ../MINI_REDIS_LEARNING_GUIDE.md

# 2. Study the historical timeline
cat ../HISTORICAL_TIMELINE.md

# 3. Start with Phase 1
cat docs/adrs/002-sds-simple-dynamic-strings.md

# 4. Implement SDS
vim src/sds.c

# 5. Test
make test-sds

# 6. Move to next component!
```

**Let's build Redis from scratch and truly understand how it works!** 🎓✨

---

*Remember: The goal is learning, not building production Redis. Take your time, understand each decision, and enjoy the journey!*

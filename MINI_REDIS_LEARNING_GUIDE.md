# Mini-Redis Learning Guide
## Building Redis from Scratch - A Reasoning-Based Approach

**Based on Redis Codebase Analysis**

---

## 🎯 Quick Reference

### What's in Redis

| Component | Lines of Code | Purpose |
|-----------|--------------|---------|
| **Total Code** | ~180,000 lines | Complete Redis server |
| **Core Components** | 8 major systems | Networking, Event Loop, Data Structures, Persistence, Replication, Cluster, Pub/Sub, Scripting |
| **Data Types** | 6+ types | String, List, Hash, Set, Sorted Set, Stream, + modules |
| **Commands** | 200+ | Full Redis command set |
| **Network Protocol** | RESP | Redis Serialization Protocol |

### What Your Mini Version Should Have

| Component | Target Size | Description |
|-----------|-------------|-------------|
| **Target Size** | 3,000-5,000 lines | Learning-focused implementation |
| **Core Commands** | ~30 commands | Essential operations |
| **Basic Types** | 3 types | String, List, Hash |
| **Event Loop** | Single-threaded | Simple epoll/kqueue |
| **Protocol** | RESP2 | Basic request/response |
| **Persistence** | RDB only | Simple snapshots |
| **Memory** | Manual management | No complex GC |

---

## 🏗️ Architecture Overview

```
Client Connection
        ↓
   NETWORKING         (300-500 lines)
   ├─ Accept connections
   ├─ Read requests
   └─ Write responses
        ↓
  PROTOCOL PARSER     (400-600 lines)
  ├─ RESP parsing
  ├─ Command parsing
  └─ Argument validation
        ↓
  COMMAND DISPATCHER  (200-300 lines)
  ├─ Command lookup
  ├─ Execute handler
  └─ Response formatting
        ↓
  DATA STRUCTURES     (1,000-1,500 lines)
  ├─ String (SDS)
  ├─ Hash (Dict)
  ├─ List (Linked List)
  └─ Key-Value Store
        ↓
  EVENT LOOP          (200-400 lines)
  ├─ Socket events
  ├─ Timer events
  └─ File events
        ↓
  PERSISTENCE         (500-700 lines)
  ├─ RDB save
  ├─ RDB load
  └─ Background save
        ↓
    Results
```

---

## 📚 Component Design Details

### 1. EVENT LOOP (200-400 lines)

**Purpose:** Multiplex I/O operations efficiently

**Core concepts:**
- Non-blocking I/O
- Event-driven architecture
- File events (sockets)
- Time events (timers)

**Simplified Implementation:**

```c
// Event types
#define AE_READABLE 1
#define AE_WRITABLE 2
#define AE_FILE_EVENTS 1
#define AE_TIME_EVENTS 2

typedef struct aeFileEvent {
    int fd;
    int mask;  // AE_READABLE | AE_WRITABLE
    void (*rfileProc)(int fd, void *clientData);
    void (*wfileProc)(int fd, void *clientData);
    void *clientData;
} aeFileEvent;

typedef struct aeEventLoop {
    int maxfd;
    aeFileEvent *events;
    void *apidata;  // Platform-specific data (epoll/kqueue)
    int stop;
} aeEventLoop;
```

**Key functions:**
- `aeCreateEventLoop()` → Initialize event loop
- `aeCreateFileEvent()` → Register socket for events
- `aeProcessEvents()` → Wait and process events
- `aeMain()` → Main event loop

**Reference:** `/home/user/redis/src/ae.c` (~511 lines)

**Simplifications:**
- Use only epoll on Linux (skip kqueue, select, evport)
- No ae_evport.c, ae_kqueue.c complexity
- Simple time event handling (no cron-like)

---

### 2. NETWORKING (300-500 lines)

**Purpose:** Handle client connections and I/O

**Core components:**
- Accept new connections
- Read from clients
- Write to clients
- Handle connection errors

**Data structure:**

```c
typedef struct client {
    int fd;                 // Socket file descriptor
    sds querybuf;          // Input buffer
    list *reply;           // Output buffer (list of sds)
    int argc;              // Number of arguments
    robj **argv;           // Arguments array
    int flags;             // CLIENT_* flags
    time_t lastinteraction; // Last interaction time
} client;

// Client flags
#define CLIENT_CLOSE_AFTER_REPLY 1
#define CLIENT_BLOCKED 2
```

**Key functions:**
- `createClient(int fd)` → Create new client
- `readQueryFromClient(int fd, void *privdata)` → Read request
- `writeToClient(int fd, void *privdata)` → Send response
- `freeClient(client *c)` → Close and cleanup

**Reference:** `/home/user/redis/src/networking.c` (~5208 lines)

**Simplifications:**
- No pipelining initially
- No pub/sub
- No blocking operations
- Simple buffer management

---

### 3. PROTOCOL - RESP Parser (400-600 lines)

**Purpose:** Parse Redis Serialization Protocol (RESP)

**RESP types to support:**

```
Simple Strings: +OK\r\n
Errors:         -ERR unknown command\r\n
Integers:       :1000\r\n
Bulk Strings:   $6\r\nfoobar\r\n
Arrays:         *2\r\n$3\r\nGET\r\n$3\r\nkey\r\n
```

**Example implementation:**

```c
// Process client query buffer
int processInputBuffer(client *c) {
    while(sdslen(c->querybuf)) {
        // RESP parsing
        if (c->querybuf[0] == '*') {
            // Multi-bulk request
            if (processMultibulkBuffer(c) != C_OK) break;
        } else {
            // Inline request (for redis-cli)
            if (processInlineBuffer(c) != C_OK) break;
        }

        // Execute command
        if (c->argc) {
            processCommand(c);
        }
    }
    return C_OK;
}
```

**Key functions:**
- `processMultibulkBuffer()` → Parse array format
- `processInlineBuffer()` → Parse simple format
- `addReply()` → Format response
- `addReplyBulk()` → Format bulk string response

**Reference:** `/home/user/redis/src/networking.c` (protocol parsing section)

---

### 4. DATA STRUCTURES

#### 4.1 Simple Dynamic Strings - SDS (300-400 lines)

**Purpose:** Memory-safe string handling

```c
typedef char *sds;

struct sdshdr {
    unsigned int len;      // String length
    unsigned int free;     // Free space available
    char buf[];           // Actual string data
};

// Get header from sds pointer
#define SDS_HDR(s) ((struct sdshdr *)((s)-(sizeof(struct sdshdr))))
```

**Key functions:**
- `sdsempty()` → Create empty string
- `sdsnew(const char *init)` → Create from C string
- `sdscat(sds s, const char *t)` → Concatenate
- `sdsfree(sds s)` → Free string

**Reference:** `/home/user/redis/src/sds.c` (~1560 lines)

**Simplifications:**
- Single sdshdr type (Redis has 5 different sizes)
- No lazy free
- Simple growth strategy

---

#### 4.2 Hash Table - Dict (500-700 lines)

**Purpose:** O(1) key-value storage

```c
typedef struct dictEntry {
    void *key;
    void *val;
    struct dictEntry *next;  // Collision chaining
} dictEntry;

typedef struct dictht {
    dictEntry **table;
    unsigned long size;
    unsigned long sizemask;  // size - 1
    unsigned long used;
} dictht;

typedef struct dict {
    dictht ht[2];           // Two hash tables for rehashing
    long rehashidx;         // -1 if not rehashing
} dict;
```

**Key operations:**
- `dictAdd()` → Add key-value pair
- `dictFind()` → Find entry by key
- `dictDelete()` → Remove entry
- `dictRehash()` → Incremental rehashing

**Reference:** `/home/user/redis/src/dict.c` (~2346 lines)

**Simplifications:**
- Single hash table (no incremental rehashing initially)
- SipHash for hashing (simpler than MurmurHash)
- No iterator safety

---

#### 4.3 Linked List - adlist (200-300 lines)

**Purpose:** Generic doubly-linked list

```c
typedef struct listNode {
    struct listNode *prev;
    struct listNode *next;
    void *value;
} listNode;

typedef struct list {
    listNode *head;
    listNode *tail;
    unsigned long len;
    void (*free)(void *ptr);     // Value destructor
    void *(*dup)(void *ptr);     // Value duplicator
    int (*match)(void *ptr, void *key);  // Value comparator
} list;
```

**Reference:** `/home/user/redis/src/adlist.c`

---

### 5. REDIS OBJECT SYSTEM (400-600 lines)

**Purpose:** Unified object representation

```c
typedef struct redisObject {
    unsigned type:4;        // OBJ_STRING, OBJ_LIST, OBJ_HASH
    unsigned encoding:4;    // How data is stored
    unsigned lru:24;        // LRU time or LFU data
    int refcount;          // Reference count
    void *ptr;             // Actual data
} robj;

// Object types
#define OBJ_STRING 0
#define OBJ_LIST 1
#define OBJ_HASH 2

// Object encodings
#define OBJ_ENCODING_RAW 0      // Simple dynamic string
#define OBJ_ENCODING_INT 1      // Long integer
#define OBJ_ENCODING_HT 2       // Hash table (dict)
#define OBJ_ENCODING_LINKEDLIST 3  // Doubly linked list
```

**Key functions:**
- `createObject(int type, void *ptr)` → Create new object
- `decrRefCount(robj *o)` → Decrement reference
- `incrRefCount(robj *o)` → Increment reference
- `createStringObject(const char *ptr, size_t len)` → String

**Reference:** `/home/user/redis/src/object.c`

---

### 6. DATABASE & KEY SPACE (300-500 lines)

**Purpose:** Manage the key-value database

```c
typedef struct redisDb {
    dict *dict;            // Main key space
    dict *expires;         // Keys with expiration
    int id;               // Database number (0-15)
} redisDb;

typedef struct redisServer {
    redisDb *db;           // Array of databases
    int dbnum;            // Number of databases (default 16)
    aeEventLoop *el;      // Event loop
    list *clients;        // Connected clients
    int port;             // Listening port
    char *bindaddr;       // Bind address
    // ... more fields
} redisServer;
```

**Key operations:**
- `lookupKey(redisDb *db, robj *key)` → Find key
- `dbAdd(redisDb *db, robj *key, robj *val)` → Add key
- `dbDelete(redisDb *db, robj *key)` → Delete key
- `setExpire(redisDb *db, robj *key, long long when)` → Set TTL

**Reference:** `/home/user/redis/src/db.c`

---

### 7. COMMAND PROCESSING (400-600 lines)

**Purpose:** Execute Redis commands

```c
typedef void redisCommandProc(client *c);

struct redisCommand {
    char *name;
    redisCommandProc *proc;  // Function pointer
    int arity;              // Number of arguments (-N = >= N)
    char *sflags;           // Flags: "wm" = write, may-replicate
};

// Command table
struct redisCommand redisCommandTable[] = {
    {"get", getCommand, 2, "r"},
    {"set", setCommand, -3, "wm"},
    {"del", delCommand, -2, "w"},
    {"exists", existsCommand, -2, "r"},
    {"incr", incrCommand, 2, "wm"},
    {"lpush", lpushCommand, -3, "wm"},
    {"lpop", lpopCommand, 2, "w"},
    {"hset", hsetCommand, -4, "wm"},
    {"hget", hgetCommand, 3, "r"},
    // ... more commands
    {NULL, NULL, 0, NULL}
};
```

**Command handler example:**

```c
// GET key
void getCommand(client *c) {
    robj *o = lookupKeyRead(c->db, c->argv[1]);

    if (o == NULL) {
        addReply(c, shared.nullbulk);  // $-1\r\n
    } else {
        if (o->type != OBJ_STRING) {
            addReply(c, shared.wrongtypeerr);
        } else {
            addReplyBulk(c, o);
        }
    }
}

// SET key value
void setCommand(client *c) {
    setGenericCommand(c, 0, c->argv[1], c->argv[2], NULL);
}
```

**Reference:** `/home/user/redis/src/t_string.c`, `t_list.c`, `t_hash.c`

---

### 8. PERSISTENCE - RDB (500-700 lines)

**Purpose:** Save/load database snapshots

**RDB file format (simplified):**

```
REDIS<version>
<database-selector>
<key-value-pairs>
...
EOF
<checksum>
```

**Key functions:**

```c
// Save database to disk
int rdbSave(char *filename) {
    // 1. Create temp file
    // 2. Write magic "REDIS0009"
    // 3. For each database:
    //    - Write DB selector
    //    - For each key-value:
    //      - Write type
    //      - Write key
    //      - Write value
    //      - Write expiry if exists
    // 4. Write EOF
    // 5. Write checksum
    // 6. Rename temp to final

    FILE *fp = fopen(tmpfile, "w");
    rioInitWithFile(&rdb, fp);

    if (rdbSaveRio(&rdb, NULL) == C_ERR) {
        fclose(fp);
        unlink(tmpfile);
        return C_ERR;
    }

    fclose(fp);
    rename(tmpfile, filename);
    return C_OK;
}

// Load database from disk
int rdbLoad(char *filename) {
    // 1. Open file
    // 2. Read and verify magic
    // 3. Read objects until EOF
    // 4. Verify checksum

    FILE *fp = fopen(filename, "r");
    rioInitWithFile(&rdb, fp);

    if (rdbLoadRio(&rdb, NULL) == C_ERR) {
        fclose(fp);
        return C_ERR;
    }

    fclose(fp);
    return C_OK;
}
```

**Reference:** `/home/user/redis/src/rdb.c` (~4190 lines)

**Simplifications:**
- No compression
- No background saving (fork) initially
- Simple type encoding
- No version migration

---

### 9. MAIN SERVER (300-500 lines)

**Purpose:** Initialize and run the server

```c
struct redisServer server;  // Global server state

int main(int argc, char **argv) {
    // 1. Initialize server config
    initServerConfig();

    // 2. Parse arguments
    if (argc >= 2) {
        loadServerConfig(argv[1]);
    }

    // 3. Initialize server
    initServer();

    // 4. Load data from disk
    if (server.rdb_filename) {
        rdbLoad(server.rdb_filename);
    }

    // 5. Start event loop
    aeSetBeforeSleepProc(server.el, beforeSleep);
    aeMain(server.el);

    // 6. Cleanup
    aeDeleteEventLoop(server.el);
    return 0;
}

void initServer(void) {
    // Create databases
    server.db = zmalloc(sizeof(redisDb) * server.dbnum);
    for (int j = 0; j < server.dbnum; j++) {
        server.db[j].dict = dictCreate();
        server.db[j].expires = dictCreate();
        server.db[j].id = j;
    }

    // Create event loop
    server.el = aeCreateEventLoop(server.maxclients + 1024);

    // Open TCP listening socket
    server.ipfd = anetTcpServer(server.bindaddr, server.port);

    // Register accept handler
    aeCreateFileEvent(server.el, server.ipfd, AE_READABLE,
        acceptTcpHandler, NULL);

    // Create time event for serverCron
    aeCreateTimeEvent(server.el, 1, serverCron, NULL, NULL);
}
```

**Reference:** `/home/user/redis/src/server.c` (~7801 lines)

---

## 📅 Implementation Roadmap

### Phase 1: Foundation (Week 1, ~800 lines)

**Goal:** Basic server that accepts connections

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 1.1 | SDS implementation | 200 | Memory-safe strings |
| 1.2 | Event loop (ae.c) | 200 | Event-driven I/O |
| 1.3 | Networking basics | 200 | Accept connections, basic I/O |
| 1.4 | RESP parser | 200 | Protocol parsing |

**Test:** Connect with telnet, send `*1\r\n$4\r\nPING\r\n`, receive `+PONG\r\n`

---

### Phase 2: Core Data Structures (Week 2, ~1000 lines)

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 2.1 | Hash table (dict.c) | 400 | Hash tables, collision handling |
| 2.2 | Redis object system | 200 | Type system, ref counting |
| 2.3 | Database & key space | 200 | Key-value store |
| 2.4 | String commands (GET/SET) | 200 | Command processing |

**Test:** `SET key value`, `GET key`

---

### Phase 3: More Commands (Week 3, ~800 lines)

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 3.1 | Linked list | 150 | Generic data structures |
| 3.2 | List commands (LPUSH/RPUSH/LPOP/RPOP) | 250 | List operations |
| 3.3 | Hash commands (HSET/HGET/HDEL) | 250 | Hash operations |
| 3.4 | Utility commands (DEL/EXISTS/KEYS) | 150 | Database operations |

**Test:** Full list and hash operations

---

### Phase 4: Persistence (Week 4, ~700 lines)

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 4.1 | RDB save format | 300 | Serialization |
| 4.2 | RDB load | 250 | Deserialization |
| 4.3 | Background save (fork) | 150 | Process forking |

**Test:** Save database, restart server, data persists

---

### Phase 5: Advanced Features (Week 5+, ~700 lines)

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 5.1 | Expiration (TTL) | 200 | Time-based eviction |
| 5.2 | LRU eviction | 200 | Memory management |
| 5.3 | Pipelining | 150 | Performance optimization |
| 5.4 | Pub/Sub basics | 150 | Message passing |

---

## 🗂️ File Organization

```
mini-redis/
├── README.md
├── LEARNING_GUIDE.md (this file)
├── HISTORICAL_TIMELINE.md
├── Makefile
│
├── docs/
│   ├── adrs/
│   │   ├── 001-event-loop-design.md
│   │   ├── 002-sds-vs-c-strings.md
│   │   ├── 003-dict-implementation.md
│   │   ├── 004-resp-protocol.md
│   │   └── ...
│   ├── comparisons/
│   │   ├── event-loop-comparison.md
│   │   ├── data-structures-comparison.md
│   │   └── ...
│   ├── diagrams/
│   │   ├── architecture.svg
│   │   ├── event-loop.svg
│   │   └── command-flow.svg
│   ├── checkpoints/
│   │   ├── phase1-checkpoint.md
│   │   ├── phase2-checkpoint.md
│   │   └── ...
│   └── references/
│       ├── redis-history.md
│       ├── resp-protocol-spec.md
│       └── papers.md
│
├── src/
│   ├── server.c          # Main server (300 lines)
│   ├── server.h          # Server structures
│   ├── ae.c              # Event loop (200 lines)
│   ├── ae.h
│   ├── anet.c            # Networking utilities (200 lines)
│   ├── anet.h
│   ├── networking.c      # Client I/O (300 lines)
│   ├── sds.c             # String implementation (300 lines)
│   ├── sds.h
│   ├── dict.c            # Hash table (400 lines)
│   ├── dict.h
│   ├── adlist.c          # Linked list (150 lines)
│   ├── adlist.h
│   ├── object.c          # Object system (200 lines)
│   ├── db.c              # Database operations (300 lines)
│   ├── rdb.c             # Persistence (500 lines)
│   ├── commands.c        # Command table (200 lines)
│   ├── t_string.c        # String commands (200 lines)
│   ├── t_list.c          # List commands (250 lines)
│   ├── t_hash.c          # Hash commands (250 lines)
│   └── README.md
│
├── tests/
│   ├── unit/
│   │   ├── test_sds.c
│   │   ├── test_dict.c
│   │   └── ...
│   ├── integration/
│   │   ├── test_commands.tcl
│   │   └── ...
│   └── benchmarks/
│       └── benchmark.c
│
├── examples/
│   ├── 01-ping.txt
│   ├── 02-set-get.txt
│   ├── 03-list-ops.txt
│   └── ...
│
└── tools/
    ├── redis-cli-mini.c   # Simple CLI
    └── protocol-viewer.py  # RESP visualizer
```

---

## 🎓 Architecture Decision Record Template

Each commit includes an ADR:

```markdown
# ADR-XXX: [Decision Title]

**Status:** Accepted
**Date:** 2025-01-XX
**Commit:** [hash]
**Redis Reference:** [file:line]
**Related Docs:** [links]

## Context

What problem are we solving?
What constraints exist?

## Decision

What approach did we choose?

### Code Example

```c
// Our mini-redis implementation
[code snippet]
```

## Rationale

### Why This Approach?
1. Reason 1
2. Reason 2

### Alternatives Considered
- **Alternative A:** [why rejected]
- **Alternative B:** [why rejected]

## Redis Comparison

### What Redis Does
[Explanation + file references]

### What We're Doing Differently
[Simplifications + rationale]

## Historical Evolution

- **Redis 1.0 (2009):** [original approach]
- **Redis 2.0 (2010):** [major change]
- **Redis 7.0 (2023):** [modern approach]

## Trade-offs

### Benefits
✅ Benefit 1
✅ Benefit 2

### Limitations
❌ Limitation 1
❌ Limitation 2

## Learning Outcomes

After this commit, you should understand:
1. [Concept 1]
2. [Concept 2]
3. [Concept 3]

## References

- Redis: `/home/user/redis/[file]:[lines]`
- Documentation: [link]
- Paper: [if applicable]

## Exercises

1. [Hands-on exercise]
2. [Extension challenge]
3. [Debugging task]
```

---

## 📊 Historical Technical Timeline

### Redis Evolution Mapped to Mini-Redis

| Year | Redis Version | Major Feature | Mini-Redis Phase |
|------|---------------|---------------|------------------|
| 2009 | 1.0 | Initial release - single-threaded event loop | Phase 1: Event loop |
| 2010 | 2.0 | Virtual memory (later removed), Hash type | Phase 3: Hash commands |
| 2011 | 2.4 | Persistence improvements | Phase 4: RDB |
| 2012 | 2.6 | Lua scripting | (Skip for mini) |
| 2013 | 2.8 | Partial resynchronization | (Skip for mini) |
| 2015 | 3.0 | Redis Cluster | (Skip for mini) |
| 2016 | 3.2 | GEO commands | (Skip for mini) |
| 2018 | 5.0 | Streams data type | (Skip for mini) |
| 2020 | 6.0 | I/O threading, ACLs | (Skip for mini) |
| 2022 | 7.0 | Redis Functions | (Skip for mini) |

**Key Insight:** We're building Redis 1.x with some 2.x features.

---

## 🎯 Learning Checkpoint Template

```markdown
# Phase X Checkpoint: [Phase Name]

## Self-Assessment Quiz

### Conceptual Understanding

1. **Question:** Why does Redis use an event loop instead of threads?
   - **Answer:** [expected answer]
   - **Reference:** ADR-001

2. **Question:** What is the difference between SDS and C strings?
   - **Answer:** [expected answer]
   - **Reference:** ADR-002

### Code Comprehension

1. **Question:** What does this code do?
```c
while (c->querybuf && sdslen(c->querybuf) >= 4) {
    if (c->querybuf[0] == '*') {
        // Process multibulk
    }
}
```
   - **Answer:** [explanation]

## Hands-On Exercises

### Exercise 1: Add APPEND Command

**Task:** Implement the APPEND command
**Difficulty:** ⭐⭐☆☆☆
**Time:** 30 minutes
**Learning Goal:** Understand string operations

**Hints:**
- Look at `setCommand()` in `t_string.c`
- Use `sdscat()` from SDS library
- Handle non-existent keys

### Exercise 2: Debug Protocol Error

**Task:** Fix the bug that causes protocol errors
**Difficulty:** ⭐⭐⭐☆☆
**Bug:** Server crashes when receiving incomplete RESP

## Comparative Analysis

### Mini-Redis vs Real Redis

| Aspect | Mini-Redis | Real Redis | Why Different? |
|--------|------------|------------|----------------|
| Event loop | 200 lines | 511 lines | No ae_kqueue, ae_evport |
| Dict | 400 lines | 2346 lines | No incremental rehashing |
| SDS | 300 lines | 1560 lines | Single type vs 5 types |

## Performance Benchmark

Run `make benchmark` and analyze:

**Expected results:**
- SET: ~5,000 ops/sec (vs Redis: ~100,000)
- GET: ~8,000 ops/sec (vs Redis: ~150,000)

**Bottlenecks:**
- No I/O threading
- Simple dict (no rehashing)
- No pipelining

## Next Steps

Before Phase X+1, ensure you:
- ✅ Explain event loop to someone
- ✅ Implement INCR command yourself
- ✅ Read real Redis ae.c comfortably
```

---

## 🔑 Key Design Decisions for Mini Version

### 1. Event Loop Implementation

**Redis uses:** Platform-specific (epoll, kqueue, evport, select)
**Recommendation:** Epoll only (Linux), simple fallback

### 2. Data Structure Encodings

**Redis uses:** Multiple encodings per type (e.g., ziplist, linkedlist, intset)
**Recommendation:** One encoding per type initially

### 3. Memory Management

**Redis uses:** jemalloc, zmalloc wrappers, lazy free
**Recommendation:** Simple malloc/free, manual memory tracking

### 4. Persistence

**Redis uses:** RDB + AOF
**Recommendation:** RDB only

### 5. Concurrency

**Redis uses:** Single-threaded with I/O threads (6.0+)
**Recommendation:** Pure single-threaded

### 6. Protocol

**Redis uses:** RESP2 and RESP3
**Recommendation:** RESP2 only

### 7. Command Table

**Redis uses:** 200+ commands
**Recommendation:** ~30 essential commands

---

## 🧪 Testing Strategy

### Unit Tests (per component)

- **SDS:** String operations
- **Dict:** Hash table operations
- **Event loop:** Event handling
- **RESP:** Protocol parsing

### Integration Tests (Redis commands)

```tcl
# test_string.tcl
test "SET and GET string value" {
    r set mykey "Hello"
    r get mykey
} {Hello}

test "INCR increments integer" {
    r set counter 100
    r incr counter
    r get counter
} {101}
```

### Benchmark Tests

```bash
./mini-redis-benchmark -t set,get -n 10000
```

---

## ⚠️ Common Pitfalls to Avoid

| Pitfall | Solution |
|---------|----------|
| Blocking I/O | Always use non-blocking sockets |
| Buffer overflows | Use SDS, never C strings |
| Memory leaks | Track all allocations, use refcounting |
| Protocol errors | Parse RESP carefully, handle incomplete data |
| No error handling | Check all return values |
| Premature optimization | Get it working first |

---

## 📖 Reference Guide

### Essential Redis Files

#### Core Infrastructure
- `/home/user/redis/src/server.h` - Main structures
- `/home/user/redis/src/server.c` - Server initialization
- `/home/user/redis/src/ae.c` - Event loop
- `/home/user/redis/src/networking.c` - Client I/O

#### Data Structures
- `/home/user/redis/src/sds.c` - Simple Dynamic Strings
- `/home/user/redis/src/dict.c` - Hash table
- `/home/user/redis/src/adlist.c` - Linked list

#### Commands
- `/home/user/redis/src/t_string.c` - String commands
- `/home/user/redis/src/t_list.c` - List commands
- `/home/user/redis/src/t_hash.c` - Hash commands

#### Persistence
- `/home/user/redis/src/rdb.c` - RDB format

### External Resources

**Redis Documentation:**
- [Redis Protocol Specification](https://redis.io/docs/reference/protocol-spec/)
- [Redis Design Patterns](https://redis.io/docs/manual/patterns/)
- [Redis Internals](https://redis.io/docs/reference/internals/)

**Academic Papers:**
- "The Design and Implementation of Redis" - Salvatore Sanfilippo
- "Event-driven Architecture" - Various sources

**Historical Context:**
- [Redis Timeline](https://redis.io/docs/about/)
- [Antirez's Blog](http://antirez.com/) - Creator's insights

---

## 🚀 Getting Started

### Prerequisites

```bash
# Install dependencies
sudo apt-get install gcc make

# Clone the repository
cd /home/user/redis
```

### Build Mini-Redis (Phase 1 complete)

```bash
cd mini-redis
make

# Run server
./mini-redis-server

# In another terminal
./mini-redis-cli
> PING
PONG
```

---

## 📈 Progress Tracking

### Commit Message Format

```
[Phase X.Y] Title - Historical Context

Brief description of implementation.

Redis Reference: src/file.c:100-200
Historical Note: This mirrors Redis X.Y feature

Design Decisions:
- Decision 1: [rationale]
- Decision 2: [rationale]

Trade-offs:
- Simplified [X] to focus on learning [Y]

Learning Outcomes:
1. Understand [concept]
2. See [feature] implementation
3. Compare [approach A] vs [approach B]

See docs/adrs/ADR-XXX.md for details.
```

---

## 🎓 What You'll Learn

| Phase | Concepts |
|-------|----------|
| **Phase 1** | Event-driven programming, Non-blocking I/O, Protocol design |
| **Phase 2** | Hash tables, Memory management, Type systems |
| **Phase 3** | Data structure implementation, API design |
| **Phase 4** | Serialization, File I/O, Process forking |
| **Phase 5** | Caching strategies, Memory eviction, Performance optimization |

---

## ✅ Success Criteria

You'll know you've succeeded when you can:

1. **Explain** Redis architecture to someone else
2. **Modify** Redis source code confidently
3. **Implement** new Redis commands yourself
4. **Debug** Redis issues using knowledge of internals
5. **Optimize** Redis performance understanding trade-offs

---

## 🤝 Contributing to Learning

As you build Mini-Redis:

1. **Document** your insights in ADRs
2. **Share** interesting findings
3. **Create** additional exercises
4. **Improve** this guide

---

## 📝 Next Steps

Ready to start? Here's your path:

1. ✅ Read this guide thoroughly
2. ✅ Set up development environment
3. ✅ Review Phase 1 ADRs
4. ✅ Start with Commit 1.1: SDS implementation
5. ✅ Test each phase before moving forward

**Let's build Redis from scratch and deeply understand one of the most elegant codebases in systems programming!** 🚀

---

*This guide is a living document. As you learn, update it with your insights.*

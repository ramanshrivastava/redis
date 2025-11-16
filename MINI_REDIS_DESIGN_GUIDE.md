# Mini Redis Learning Guide
**Based on Redis Codebase Analysis**

## Quick Reference

### What's in Redis
- **Total Code**: ~180,000 lines of C
- **Main Components**: 8 core subsystems
- **Data Structures**: 12+ custom implementations
- **Data Types**: 9 user-facing types
- **Commands**: 400+ commands
- **Protocol**: RESP (REdis Serialization Protocol)

### What Your Mini Version Should Have
- **Target Size**: 8,000-12,000 lines of C
- **Core Commands**: ~40-50
- **Data Types**: 5 (String, List, Set, Hash, Sorted Set)
- **Persistence**: Basic RDB snapshots
- **Networking**: Single-threaded event loop
- **Memory**: Simple reference counting (no lazy free initially)

---

## Architecture Overview

```
Redis Client (redis-cli)
         ↓
    NETWORKING LAYER       (1,500-2,000 lines)
    ├─ TCP Socket Server
    ├─ RESP Parser
    └─ Client Management
         ↓
    COMMAND DISPATCH       (800-1,200 lines)
    ├─ Command Table
    ├─ Argument Validation
    └─ Command Execution
         ↓
    DATABASE LAYER         (1,000-1,500 lines)
    ├─ Key-Value Operations
    ├─ Expiration Handling
    └─ Type Checking
         ↓
    OBJECT SYSTEM          (800-1,200 lines)
    ├─ robj Structure
    ├─ Reference Counting
    └─ Type Polymorphism
         ↓
    DATA STRUCTURES        (2,500-3,500 lines)
    ├─ Hash Table (dict)
    ├─ Dynamic Strings (sds)
    ├─ Linked List
    ├─ Skip List
    └─ Integer Set
         ↓
    PERSISTENCE LAYER      (1,000-1,500 lines)
    ├─ RDB Snapshots
    └─ Basic AOF
         ↓
    EVENT LOOP             (500-800 lines)
    └─ ae (Async Events)
         ↓
    MEMORY MANAGEMENT      (400-600 lines)
    └─ zmalloc
```

---

## Component Design Details

### 1. EVENT LOOP (500-800 lines)
**Purpose**: Asynchronous I/O multiplexing for handling multiple clients

**What it does**:
- Monitor file descriptors (sockets) for read/write events
- Execute time-based events (timers)
- Dispatch events to handlers
- Main server loop

**Simplified Implementation**:
```c
typedef struct aeEventLoop {
    int maxfd;              // Highest file descriptor
    aeFileEvent *events;    // File events array
    aeTimeEvent *timeEvents; // Time events list
    int stop;               // Stop flag
    void *apidata;          // Platform-specific data (epoll, kqueue)
} aeEventLoop;

typedef struct aeFileEvent {
    int fd;
    int mask;  // AE_READABLE | AE_WRITABLE
    aeFileProc *rfileProc;  // Read handler
    aeFileProc *wfileProc;  // Write handler
    void *clientData;
} aeFileEvent;
```

**Key Functions**:
- `aeCreateEventLoop(int size)` → Create event loop
- `aeCreateFileEvent(fd, mask, proc, data)` → Register file event
- `aeDeleteFileEvent(fd, mask)` → Unregister event
- `aeProcessEvents(flags)` → Process pending events
- `aeMain(eventLoop)` → Main event loop

**Redis Reference**: `/home/user/redis/src/ae.c` (511 lines)

**Simplifications for MVP**:
- Use `select()` or `epoll()` only (no kqueue, evport)
- No before/after sleep hooks
- Simple time event list (not optimized)

---

### 2. NETWORKING LAYER (1,500-2,000 lines)

**Purpose**: Handle client connections and RESP protocol

#### 2a. Low-level Socket Operations (300-400 lines)
**Files**: anet.c equivalent

**Key Operations**:
- Create non-blocking TCP server socket
- Accept incoming connections
- Read/write with error handling
- Set socket options (TCP_NODELAY, SO_KEEPALIVE)

```c
int anetTcpServer(char *err, int port, char *bindaddr);
int anetAccept(char *err, int serversock, char *ip, int *port);
int anetNonBlock(char *err, int fd);
int anetRead(int fd, char *buf, int count);
int anetWrite(int fd, char *buf, int count);
```

**Redis Reference**: `/home/user/redis/src/anet.c` (813 lines)

#### 2b. RESP Protocol Parser (400-600 lines)
**Purpose**: Parse Redis Serialization Protocol

**RESP Types**:
- Simple Strings: `+OK\r\n`
- Errors: `-ERR unknown command\r\n`
- Integers: `:1000\r\n`
- Bulk Strings: `$5\r\nhello\r\n`
- Arrays: `*2\r\n$3\r\nGET\r\n$3\r\nkey\r\n`

```c
typedef struct {
    int type;           // RESP_STRING, RESP_ARRAY, etc.
    long long integer;  // For integer type
    char *str;          // For string type
    size_t len;         // String length
    struct redisReply **element; // For array type
    size_t elements;    // Array size
} redisReply;

int parseRESP(char *buf, size_t len, redisReply **reply);
```

**Redis Reference**: `/home/user/redis/src/networking.c` (5,208 lines - includes much more)

#### 2c. Client Management (800-1,000 lines)
**Purpose**: Track client state and buffers

```c
typedef struct client {
    int fd;                 // Socket file descriptor
    sds querybuf;           // Input buffer (pending commands)
    int argc;               // Parsed command argument count
    robj **argv;            // Parsed command arguments
    struct redisCommand *cmd; // Current command
    list *reply;            // Output buffer (replies)
    int flags;              // CLIENT_SLAVE, CLIENT_MONITOR, etc.
    time_t lastinteraction; // Last time client interacted
} client;
```

**Key Functions**:
- `createClient(fd)` → Create new client
- `freeClient(client)` → Free client resources
- `processInputBuffer(client)` → Parse commands from query buffer
- `addReply(client, obj)` → Add response to output buffer
- `writeToClient(fd, client)` → Send buffered replies

**Redis Reference**: `/home/user/redis/src/networking.c`

---

### 3. DATA STRUCTURES (2,500-3,500 lines)

#### 3a. Dynamic Strings - SDS (400-500 lines)
**Purpose**: Binary-safe strings with O(1) length

```c
typedef struct {
    uint32_t len;     // Current string length
    uint32_t alloc;   // Allocated space
    unsigned char flags; // Type flags
    char buf[];       // Inline character array
} sdshdr32;

sds sdsnewlen(const void *init, size_t initlen);
sds sdscat(sds s, const char *t);
void sdsfree(sds s);
size_t sdslen(const sds s);
```

**Why SDS?**:
- O(1) length retrieval (stored, not calculated)
- Binary safe (can contain null bytes)
- Reduces memory allocations with pre-allocation
- Compatible with C string functions (null-terminated)

**Redis Reference**: `/home/user/redis/src/sds.c` (1,560 lines)

**Simplified MVP**:
- Use only one size variant (sdshdr32)
- No optimizations for small strings
- Basic pre-allocation strategy

#### 3b. Hash Table - Dict (700-900 lines)
**Purpose**: Generic hash table for O(1) key-value lookups

```c
typedef struct dictEntry {
    void *key;
    void *val;
    struct dictEntry *next; // Chaining for collisions
} dictEntry;

typedef struct dictht {
    dictEntry **table;  // Hash table array
    unsigned long size; // Hash table size
    unsigned long sizemask; // Size - 1
    unsigned long used;     // Number of entries
} dictht;

typedef struct dict {
    dictType *type;     // Type-specific functions
    void *privdata;     // Private data
    dictht ht[2];       // Two hash tables for rehashing
    long rehashidx;     // Rehashing progress (-1 = not rehashing)
} dict;

typedef struct dictType {
    unsigned int (*hashFunction)(const void *key);
    void *(*keyDup)(void *privdata, const void *key);
    void *(*valDup)(void *privdata, const void *obj);
    int (*keyCompare)(void *privdata, const void *key1, const void *key2);
    void (*keyDestructor)(void *privdata, void *key);
    void (*valDestructor)(void *privdata, void *obj);
} dictType;
```

**Key Operations**:
- `dictAdd(dict, key, val)` → Add entry (O(1) average)
- `dictFind(dict, key)` → Find entry (O(1) average)
- `dictDelete(dict, key)` → Delete entry (O(1) average)
- `dictRehash(dict, n)` → Incremental rehashing

**Incremental Rehashing**:
- Redis uses two hash tables (`ht[0]` and `ht[1]`)
- When expanding/shrinking, new table is allocated in `ht[1]`
- Rehashing happens incrementally during operations
- Avoids blocking on large hash tables

**Redis Reference**: `/home/user/redis/src/dict.c` (2,346 lines)

#### 3c. Doubly Linked List (300-400 lines)
**Purpose**: Generic list for O(1) head/tail operations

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
    void *(*dup)(void *ptr);
    void (*free)(void *ptr);
    int (*match)(void *ptr, void *key);
} list;
```

**Redis Reference**: `/home/user/redis/src/adlist.c` (379 lines)

#### 3d. Skip List (500-700 lines)
**Purpose**: Sorted set implementation with O(log N) operations

```c
#define ZSKIPLIST_MAXLEVEL 32

typedef struct zskiplistNode {
    sds ele;                    // Member element
    double score;               // Score for ordering
    struct zskiplistNode *backward;
    struct zskiplistLevel {
        struct zskiplistNode *forward;
        unsigned long span;     // Distance to next node
    } level[];
} zskiplistNode;

typedef struct zskiplist {
    struct zskiplistNode *header, *tail;
    unsigned long length;       // Number of elements
    int level;                  // Current max level
} zskiplist;
```

**Why Skip Lists?**:
- Simpler than balanced trees (AVL, Red-Black)
- Probabilistic balancing (no rotations)
- Good cache locality
- Range query friendly

**Key Operations**:
- `zslInsert(zsl, score, ele)` → Insert element
- `zslDelete(zsl, score, ele)` → Delete element
- `zslGetRank(zsl, score, ele)` → Get rank
- `zslGetElementByRank(zsl, rank)` → Get by rank

**Redis Reference**: `/home/user/redis/src/t_zset.c` (contains skip list implementation)

#### 3e. Integer Set (300-400 lines)
**Purpose**: Compact encoding for sets of integers

```c
typedef struct intset {
    uint32_t encoding; // INTSET_ENC_INT16/INT32/INT64
    uint32_t length;   // Number of elements
    int8_t contents[]; // Flexible array member
} intset;
```

**Optimization**:
- Uses smallest possible integer size
- Upgrades encoding when larger int is added
- Sorted array for binary search

**Redis Reference**: `/home/user/redis/src/intset.c` (560 lines)

---

### 4. OBJECT SYSTEM (800-1,200 lines)

**Purpose**: Polymorphic object wrapper for all Redis values

```c
#define OBJ_STRING 0
#define OBJ_LIST 1
#define OBJ_SET 2
#define OBJ_ZSET 3
#define OBJ_HASH 4

#define OBJ_ENCODING_RAW 0        // Simple dynamic string
#define OBJ_ENCODING_INT 1        // Integer
#define OBJ_ENCODING_HT 2         // Hash table
#define OBJ_ENCODING_ZIPLIST 3    // Ziplist (compact)
#define OBJ_ENCODING_INTSET 4     // Integer set
#define OBJ_ENCODING_SKIPLIST 5   // Skip list
#define OBJ_ENCODING_QUICKLIST 7  // Quicklist

typedef struct redisObject {
    unsigned type:4;      // Object type (string, list, etc.)
    unsigned encoding:4;  // Encoding (how it's stored)
    unsigned lru:24;      // LRU time or LFU data
    int refcount;         // Reference count
    void *ptr;            // Pointer to actual data
} robj;
```

**Key Concept**: **Encoding-based Optimization**
- Same type can have multiple encodings
- Example: Small list → ziplist (compact), Large list → quicklist
- Automatic conversion when thresholds exceeded

**Key Functions**:
- `createObject(type, ptr)` → Create new object
- `createStringObject(ptr, len)` → Create string
- `decrRefCount(obj)` → Decrement reference count
- `incrRefCount(obj)` → Increment reference count

**Redis Reference**: `/home/user/redis/src/object.c` (1,808 lines)

**Simplified MVP**:
- Skip LRU/LFU eviction fields
- Fewer encodings per type
- Simple reference counting

---

### 5. DATABASE LAYER (1,000-1,500 lines)

**Purpose**: Core key-value database operations

```c
typedef struct redisDb {
    dict *dict;         // Main key space
    dict *expires;      // Keys with expiration time
    int id;             // Database ID (0-15)
} redisDb;

// Global server state
struct redisServer {
    redisDb *db;        // Array of databases
    int dbnum;          // Number of databases (default 16)
    // ... many other fields
};
```

**Key Operations**:
- `lookupKey(db, key)` → Find key in database
- `setKey(db, key, val)` → Set key-value pair
- `dbDelete(db, key)` → Delete key
- `setExpire(db, key, when)` → Set expiration time
- `getExpire(db, key)` → Get expiration time
- `removeExpire(db, key)` → Remove expiration

**Expiration Handling**:
1. **Passive**: Check on access (lazy deletion)
2. **Active**: Periodic scan of random keys
3. **Eviction**: When memory limit reached

**Redis Reference**: `/home/user/redis/src/db.c` (3,701 lines)

---

### 6. COMMAND EXECUTION (800-1,200 lines)

**Purpose**: Parse, validate, and execute Redis commands

```c
typedef void redisCommandProc(client *c);

struct redisCommand {
    char *name;              // Command name (e.g., "get")
    redisCommandProc *proc;  // Command handler function
    int arity;               // Number of arguments (-N = at least N)
    char *sflags;            // Flags: "w" write, "r" read, "m" random
    int flags;               // Parsed flags
    // ... command metadata
};

// Example command table entry
struct redisCommand redisCommandTable[] = {
    {"get", getCommand, 2, "rF", 0, NULL, 1, 1, 1},
    {"set", setCommand, -3, "wm", 0, NULL, 1, 1, 1},
    {"del", delCommand, -2, "w", 0, NULL, 1, -1, 1},
    // ...
};
```

**Command Execution Flow**:
1. Parse RESP from client query buffer → `argc`, `argv`
2. Lookup command in command table
3. Validate arity (argument count)
4. Call command handler: `c->cmd->proc(c)`
5. Command writes reply to client output buffer

**Example Command Implementation**:
```c
// GET key
void getCommand(client *c) {
    robj *o = lookupKeyRead(c->db, c->argv[1]);

    if (o == NULL) {
        addReply(c, shared.nullbulk);  // "$-1\r\n"
    } else {
        if (o->type != OBJ_STRING) {
            addReply(c, shared.wrongtypeerr);
        } else {
            addReplyBulk(c, o);  // "$<len>\r\n<data>\r\n"
        }
    }
}

// SET key value
void setCommand(client *c) {
    c->argv[2] = tryObjectEncoding(c->argv[2]); // Optimize encoding
    setKey(c->db, c->argv[1], c->argv[2]);
    addReply(c, shared.ok);  // "+OK\r\n"
}
```

**Redis Reference**:
- `/home/user/redis/src/server.c` → `call()`, `processCommand()`
- `/home/user/redis/src/t_string.c` → String commands
- `/home/user/redis/src/commands.def` → Command definitions

---

### 7. DATA TYPE IMPLEMENTATIONS (2,000-3,000 lines)

#### 7a. String Commands (400-600 lines)
**Commands**: GET, SET, INCR, DECR, APPEND, STRLEN

**Encoding**:
- `OBJ_ENCODING_INT`: Numbers that fit in `long`
- `OBJ_ENCODING_RAW`: Regular SDS string

```c
void setCommand(client *c);    // SET key value
void getCommand(client *c);    // GET key
void incrCommand(client *c);   // INCR key
void decrCommand(client *c);   // DECR key
void appendCommand(client *c); // APPEND key value
```

**Redis Reference**: `/home/user/redis/src/t_string.c` (1,209 lines)

#### 7b. List Commands (500-700 lines)
**Commands**: LPUSH, RPUSH, LPOP, RPOP, LRANGE, LLEN

**Encoding**:
- `OBJ_ENCODING_QUICKLIST`: Hybrid linked list + ziplist

```c
void lpushCommand(client *c);  // LPUSH key element [element ...]
void rpushCommand(client *c);  // RPUSH key element [element ...]
void lpopCommand(client *c);   // LPOP key
void rpopCommand(client *c);   // RPOP key
void lrangeCommand(client *c); // LRANGE key start stop
```

**Simplified MVP**: Use simple linked list instead of quicklist

**Redis Reference**: `/home/user/redis/src/t_list.c` (1,467 lines)

#### 7c. Set Commands (400-600 lines)
**Commands**: SADD, SREM, SISMEMBER, SMEMBERS, SCARD

**Encoding**:
- `OBJ_ENCODING_INTSET`: All elements are integers
- `OBJ_ENCODING_HT`: Hash table (keys only, values = NULL)

```c
void saddCommand(client *c);      // SADD key member [member ...]
void sremCommand(client *c);      // SREM key member [member ...]
void sismemberCommand(client *c); // SISMEMBER key member
void smembersCommand(client *c);  // SMEMBERS key
```

**Redis Reference**: `/home/user/redis/src/t_set.c` (1,862 lines)

#### 7d. Hash Commands (500-700 lines)
**Commands**: HSET, HGET, HDEL, HGETALL, HLEN

**Encoding**:
- `OBJ_ENCODING_ZIPLIST`: Small hashes (compact)
- `OBJ_ENCODING_HT`: Large hashes (hash table)

```c
void hsetCommand(client *c);    // HSET key field value [field value ...]
void hgetCommand(client *c);    // HGET key field
void hdelCommand(client *c);    // HDEL key field [field ...]
void hgetallCommand(client *c); // HGETALL key
```

**Redis Reference**: `/home/user/redis/src/t_hash.c` (4,041 lines)

#### 7e. Sorted Set Commands (600-900 lines)
**Commands**: ZADD, ZREM, ZRANGE, ZRANK, ZSCORE

**Encoding**:
- `OBJ_ENCODING_ZIPLIST`: Small sorted sets
- `OBJ_ENCODING_SKIPLIST`: Skip list + hash table

```c
void zaddCommand(client *c);   // ZADD key score member [score member ...]
void zremCommand(client *c);   // ZREM key member [member ...]
void zrangeCommand(client *c); // ZRANGE key start stop [WITHSCORES]
void zrankCommand(client *c);  // ZRANK key member
```

**Why Skip List + Hash Table?**:
- Skip list: Fast range queries, ordered iteration
- Hash table: O(1) member → score lookup

**Redis Reference**: `/home/user/redis/src/t_zset.c` (4,637 lines)

---

### 8. PERSISTENCE (1,000-1,500 lines)

#### 8a. RDB Snapshots (700-1,000 lines)
**Purpose**: Binary snapshot of entire database

**Format**:
```
REDIS<version>
[Database selector] [Key-value pairs]
[Database selector] [Key-value pairs]
...
EOF checksum
```

**Encoding**:
- Special encoding for integers, small strings
- Length encoding for efficient space usage
- Compression (LZF) for string values

**Key Functions**:
```c
int rdbSave(char *filename);           // Blocking save
int rdbSaveBackground(char *filename); // Fork & save
int rdbLoad(char *filename);           // Load from disk
```

**Fork-based Saving**:
1. Fork child process
2. Child writes RDB to temp file
3. Child renames temp → final
4. Parent continues serving requests
5. Uses Copy-on-Write (COW) memory

**Redis Reference**: `/home/user/redis/src/rdb.c` (4,190 lines)

#### 8b. AOF (Append-Only File) (300-500 lines for MVP)
**Purpose**: Log of write commands for durability

**Format**: RESP protocol commands
```
*3\r\n$3\r\nSET\r\n$3\r\nkey\r\n$5\r\nvalue\r\n
*2\r\n$3\r\nDEL\r\n$3\r\nkey\r\n
```

**Key Operations**:
- Append command to AOF after execution
- Periodic `fsync()` based on policy
- AOF rewriting (compact log by saving current state)

**Simplified MVP**:
- Basic append on write commands
- `fsync()` policy: always, everysec, or no
- Skip rewriting initially

**Redis Reference**: `/home/user/redis/src/aof.c` (2,913 lines)

---

### 9. MEMORY MANAGEMENT (400-600 lines)

**Purpose**: Track memory usage and wrap allocator

```c
void *zmalloc(size_t size);
void *zcalloc(size_t size);
void *zrealloc(void *ptr, size_t size);
void zfree(void *ptr);
size_t zmalloc_used_memory(void);
```

**Memory Tracking**:
- Track allocations globally
- Report via `INFO memory` command
- Used for eviction decisions

**Simplified MVP**:
- Use system `malloc`/`free`
- Simple counter for total allocated bytes
- No jemalloc/tcmalloc integration

**Redis Reference**: `/home/user/redis/src/zmalloc.c` (1,164 lines)

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1-2, ~2,500 lines)

**Goal**: Single-client server with basic GET/SET

1. **Event Loop** (500 lines)
   - Implement `ae.c` using `select()` or `epoll()`
   - File events, time events
   - Main event loop

2. **Networking** (800 lines)
   - TCP server socket (`anet.c`)
   - Client accept and management
   - Basic RESP parser (simple strings, bulk strings, arrays)

3. **Data Structures** (800 lines)
   - SDS (simple dynamic strings)
   - Dict (hash table with rehashing)

4. **Core Server** (400 lines)
   - Server state initialization
   - Command table structure
   - Basic GET/SET commands

**Test**: `SET key value`, `GET key` → Returns value

---

### Phase 2: More Data Types (Week 2-3, +2,000 lines)

1. **Object System** (500 lines)
   - `robj` structure
   - Reference counting
   - Type and encoding

2. **Linked List** (300 lines)
   - Generic list implementation

3. **List Commands** (500 lines)
   - LPUSH, RPUSH, LPOP, RPOP
   - LRANGE, LLEN

4. **Set Commands** (400 lines)
   - SADD, SREM, SISMEMBER
   - Use hash table encoding

5. **Database Layer** (300 lines)
   - `redisDb` structure
   - Database selection (SELECT)
   - Key operations (DEL, EXISTS, KEYS)

**Test**: List and Set operations work correctly

---

### Phase 3: Advanced Data Types (Week 3-4, +1,500 lines)

1. **Skip List** (600 lines)
   - Skip list implementation

2. **Sorted Set Commands** (500 lines)
   - ZADD, ZREM, ZRANGE, ZRANK

3. **Hash Commands** (400 lines)
   - HSET, HGET, HDEL, HGETALL

**Test**: Sorted set ordering, Hash field operations

---

### Phase 4: Persistence (Week 4-5, +1,500 lines)

1. **RDB Saving** (700 lines)
   - Binary serialization
   - SAVE command (blocking)
   - BGSAVE command (fork-based)

2. **RDB Loading** (500 lines)
   - Deserialize from file
   - Database restoration

3. **Memory Management** (300 lines)
   - zmalloc wrappers
   - Memory tracking

**Test**: Save database, restart, load successfully

---

### Phase 5: Expiration & Eviction (Week 5-6, +1,000 lines)

1. **Expiration** (500 lines)
   - EXPIRE, TTL, PERSIST commands
   - Passive expiration (on access)
   - Active expiration (periodic)

2. **Eviction** (500 lines)
   - Memory limit enforcement
   - LRU eviction policy

**Test**: Keys expire correctly, eviction triggers at memory limit

---

### Phase 6: AOF & Replication (Phase 2+)

1. **AOF** (500 lines)
   - Command logging
   - fsync policies
   - AOF loading on restart

2. **Basic Replication** (1,000+ lines)
   - SLAVEOF command
   - Full synchronization (RDB transfer)
   - Command propagation

---

## Key Design Decisions for Mini Version

| Aspect | Redis | Mini-Redis Recommendation |
|--------|-------|---------------------------|
| **Event Loop** | epoll/kqueue/evport + select fallback | `select()` or `epoll()` only |
| **I/O Threading** | Multi-threaded I/O | Single-threaded |
| **Data Structures** | 12+ custom implementations | 5 core: sds, dict, list, skiplist, intset |
| **Object Encodings** | 10+ encodings | 3-4 encodings per type |
| **Persistence** | RDB + Multi-part AOF | Simple RDB + basic AOF |
| **Replication** | Full + partial sync, diskless | Basic full sync only |
| **Clustering** | 16,384 slots, gossip protocol | Skip for MVP |
| **Modules** | Full API | Skip for MVP |
| **Scripting** | Lua, Redis Functions | Skip for MVP |
| **Memory** | jemalloc, lazy free, defrag | Simple malloc, basic tracking |
| **Eviction** | 8 policies (LRU, LFU, TTL, random) | LRU only |

---

## File Organization for Mini Redis

```
mini-redis/
├── src/
│   ├── ae.c              # Event loop (500 lines)
│   ├── anet.c            # Networking (400 lines)
│   ├── networking.c      # RESP parser, client mgmt (1,200 lines)
│   ├── sds.c             # Dynamic strings (400 lines)
│   ├── dict.c            # Hash table (800 lines)
│   ├── adlist.c          # Linked list (300 lines)
│   ├── skiplist.c        # Skip list (600 lines)
│   ├── intset.c          # Integer set (300 lines)
│   ├── object.c          # Object system (600 lines)
│   ├── db.c              # Database operations (800 lines)
│   ├── server.c          # Main server (1,000 lines)
│   ├── commands.c        # Command table (200 lines)
│   ├── t_string.c        # String commands (400 lines)
│   ├── t_list.c          # List commands (500 lines)
│   ├── t_set.c           # Set commands (400 lines)
│   ├── t_hash.c          # Hash commands (400 lines)
│   ├── t_zset.c          # Sorted set commands (700 lines)
│   ├── rdb.c             # RDB persistence (800 lines)
│   ├── aof.c             # AOF persistence (400 lines)
│   ├── expire.c          # Expiration handling (400 lines)
│   ├── evict.c           # Eviction policies (300 lines)
│   ├── zmalloc.c         # Memory management (300 lines)
│   └── util.c            # Utilities (300 lines)
├── include/
│   ├── ae.h, anet.h, sds.h, dict.h, adlist.h
│   ├── server.h          # Main server structures
│   └── ...
├── tests/
│   ├── test_sds.c
│   ├── test_dict.c
│   └── integration/
├── examples/
│   └── test_commands.txt
├── docs/
│   ├── adrs/             # Architecture Decision Records
│   ├── comparisons/      # Mini vs Real Redis
│   ├── diagrams/         # Architecture diagrams
│   └── references/       # Redis references
└── Makefile
```

**Estimated Total**: ~10,000 lines

---

## Testing Strategy

### Unit Tests (Per Component)
- **SDS**: String creation, concatenation, memory management
- **Dict**: Insert, find, delete, rehashing
- **Skip List**: Insert, delete, range queries, rank operations
- **RESP Parser**: Parse all RESP types correctly

### Integration Tests
```bash
# Test 1: Basic GET/SET
SET name "Redis"
GET name
# Expected: "Redis"

# Test 2: Lists
LPUSH mylist "world"
LPUSH mylist "hello"
LRANGE mylist 0 -1
# Expected: ["hello", "world"]

# Test 3: Sets
SADD myset 1 2 3
SISMEMBER myset 2
# Expected: 1

# Test 4: Sorted Sets
ZADD leaderboard 100 "Alice" 200 "Bob"
ZRANGE leaderboard 0 -1 WITHSCORES
# Expected: ["Alice", "100", "Bob", "200"]

# Test 5: Persistence
SET key1 value1
BGSAVE
# Restart server
GET key1
# Expected: value1

# Test 6: Expiration
SET tempkey "value" EX 2
# Wait 3 seconds
GET tempkey
# Expected: (nil)
```

---

## Performance Expectations

| Metric | Redis (Optimized) | Mini-Redis (MVP) |
|--------|-------------------|------------------|
| **Commands/sec** | 100,000+ | 10,000-50,000 |
| **Latency (GET)** | <1ms | 1-5ms |
| **Memory overhead** | ~40 bytes/key | ~60-80 bytes/key |
| **RDB save (1M keys)** | <1 second | 2-5 seconds |

Focus on correctness first, performance later.

---

## Common Pitfalls to Avoid

1. **Not handling partial reads/writes**
   - TCP is a stream, not message-based
   - Buffer incomplete commands, send buffered replies

2. **Ignoring incremental rehashing**
   - Rehashing entire hash table blocks server
   - Redis does it incrementally

3. **Memory leaks in object system**
   - Forgetting to call `decrRefCount()`
   - Test with Valgrind

4. **Incorrect RESP parsing**
   - RESP is strictly formatted
   - Handle all edge cases (empty strings, nested arrays)

5. **Fork safety**
   - `fork()` copies file descriptors
   - Close unnecessary FDs in child process

6. **Endianness in RDB**
   - Store integers in little-endian format
   - Convert on load/save

---

## References (Redis Source)

### Core Architecture
- **Event Loop**: `/home/user/redis/src/ae.c` (511 lines)
- **Server Main**: `/home/user/redis/src/server.c` (7,801 lines)
- **Networking**: `/home/user/redis/src/networking.c` (5,208 lines)

### Data Structures
- **SDS**: `/home/user/redis/src/sds.c` (1,560 lines)
- **Dict**: `/home/user/redis/src/dict.c` (2,346 lines)
- **List**: `/home/user/redis/src/adlist.c` (379 lines)
- **Skip List**: `/home/user/redis/src/t_zset.c` (contains implementation)
- **Intset**: `/home/user/redis/src/intset.c` (560 lines)

### Data Types
- **Strings**: `/home/user/redis/src/t_string.c` (1,209 lines)
- **Lists**: `/home/user/redis/src/t_list.c` (1,467 lines)
- **Sets**: `/home/user/redis/src/t_set.c` (1,862 lines)
- **Hashes**: `/home/user/redis/src/t_hash.c` (4,041 lines)
- **Sorted Sets**: `/home/user/redis/src/t_zset.c` (4,637 lines)

### Persistence
- **RDB**: `/home/user/redis/src/rdb.c` (4,190 lines)
- **AOF**: `/home/user/redis/src/aof.c` (2,913 lines)

### Database
- **DB Operations**: `/home/user/redis/src/db.c` (3,701 lines)
- **Expiration**: `/home/user/redis/src/expire.c` (931 lines)
- **Eviction**: `/home/user/redis/src/evict.c` (764 lines)

### Object System
- **Objects**: `/home/user/redis/src/object.c` (1,808 lines)

### Memory
- **zmalloc**: `/home/user/redis/src/zmalloc.c` (1,164 lines)

---

## Good Luck!

Building Redis from scratch is an excellent way to understand:
- Network programming and non-blocking I/O
- Event-driven architecture
- Data structure design and trade-offs
- Memory management in C
- Persistence strategies
- Protocol design (RESP)

Start with Phase 1 (foundation), test thoroughly, and incrementally add features. The knowledge you gain about distributed systems and high-performance servers is invaluable!

**Next Steps**: Ready to start with Phase 1? We'll implement the event loop and basic networking! 🚀

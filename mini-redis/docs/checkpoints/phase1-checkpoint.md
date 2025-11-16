# Phase 1 Checkpoint: Foundation
## Event Loop, Networking, and Protocol Parsing

**Completion Criteria:** You have a working Redis server that can accept connections and respond to PING

---

## 🎯 Learning Objectives

By the end of Phase 1, you should be able to:

✅ Explain how event-driven programming works
✅ Implement non-blocking I/O with epoll
✅ Parse the Redis RESP protocol
✅ Handle multiple concurrent clients
✅ Debug network issues with strace/tcpdump

---

## 📝 Self-Assessment Quiz

### Conceptual Understanding

#### Question 1: Event Loop Fundamentals

**Q:** Why does Redis use an event loop instead of creating a thread for each client?

<details>
<summary>Click to see answer</summary>

**Answer:**

1. **Memory efficiency:** Threads have stack overhead (~1-8MB each)
   - 10,000 clients = 10-80 GB just for stacks!
   - Event loop = minimal memory per connection (~100 bytes)

2. **No context switching:** CPU time isn't wasted switching between threads
   - Single thread = no scheduler overhead
   - Better cache locality

3. **No locking needed:** Single-threaded = no race conditions
   - Simpler code
   - Easier debugging
   - Predictable behavior

4. **I/O is the bottleneck, not CPU**
   - Redis spends most time waiting for network I/O
   - One thread can serve 10k+ clients efficiently

**Reference:** ADR-001, Historical Timeline (Redis 1.0 design)

</details>

---

#### Question 2: SDS vs C Strings

**Q:** What are the three main advantages of SDS over C strings?

<details>
<summary>Click to see answer</summary>

**Answer:**

1. **O(1) length** instead of O(n)
   ```c
   // C string: O(n)
   strlen(s);  // Scans entire string

   // SDS: O(1)
   sdslen(s);  // Just a field access
   ```

2. **Binary-safe** - can store any byte including '\0'
   ```c
   // C string: breaks at \0
   char cstr[] = "hello\0world";  // Only "hello" accessible

   // SDS: stores full length
   sds s = sdsnewlen("hello\0world", 11);  // All 11 bytes stored
   ```

3. **Buffer overflow protection**
   ```c
   // C string: unsafe
   strcat(small_buffer, huge_string);  // BOOM!

   // SDS: safe
   s = sdscat(s, huge_string);  // Automatically grows
   ```

**Bonus:** Free space tracking for efficient concatenation

**Reference:** ADR-002

</details>

---

#### Question 3: RESP Protocol

**Q:** Parse this RESP message and explain what command it represents:

```
*3\r\n$3\r\nSET\r\n$5\r\nmykey\r\n$7\r\nmyvalue\r\n
```

<details>
<summary>Click to see answer</summary>

**Answer:**

Breaking it down:

```
*3\r\n           → Array of 3 elements
$3\r\nSET\r\n   → Bulk string, 3 bytes: "SET"
$5\r\nmykey\r\n → Bulk string, 5 bytes: "mykey"
$7\r\nmyvalue\r\n → Bulk string, 7 bytes: "myvalue"
```

**Command:** `SET mykey myvalue`

**Why this format?**
- Easy to parse (length-prefixed)
- Binary-safe (length is explicit)
- Self-describing (type markers)
- Efficient (no escaping needed)

**Reference:** RESP Protocol Specification, ADR-004

</details>

---

#### Question 4: Non-blocking I/O

**Q:** What happens if you use blocking read() on a socket in an event loop?

<details>
<summary>Click to see answer</summary>

**Answer:**

**Problem:** The entire server blocks!

```c
// BAD: Blocking read
char buf[1024];
read(client_fd, buf, 1024);  // BLOCKS if no data available
// All other clients wait while we're blocked!
```

**Why it's bad:**
1. If one client is slow, ALL clients are affected
2. Can't process other events
3. Time events miss their deadlines
4. Server appears "frozen"

**Solution:** Non-blocking I/O + epoll

```c
// GOOD: Non-blocking read
fcntl(fd, F_SETFL, O_NONBLOCK);
ssize_t n = read(client_fd, buf, 1024);
if (n == -1 && errno == EAGAIN) {
    // No data available, will retry when epoll notifies us
    return;
}
```

**Reference:** ADR-001 (Event Loop Design)

</details>

---

### Code Comprehension

#### Question 5: Analyze This Code

```c
void readQueryFromClient(int fd, void *privdata) {
    client *c = (client*)privdata;
    int nread;
    char buf[PROTO_IOBUF_LEN];

    nread = read(fd, buf, PROTO_IOBUF_LEN);

    if (nread == -1) {
        if (errno == EAGAIN) {
            return;
        } else {
            freeClient(c);
            return;
        }
    } else if (nread == 0) {
        freeClient(c);
        return;
    }

    c->querybuf = sdscatlen(c->querybuf, buf, nread);
}
```

**Q:** What does this function do? Why check for EAGAIN? Why free client if nread == 0?

<details>
<summary>Click to see answer</summary>

**Answer:**

**What it does:**
1. Reads data from client socket into buffer
2. Handles error cases appropriately
3. Appends data to client's query buffer

**EAGAIN check:**
```c
if (errno == EAGAIN) {
    return;  // No data available right now, that's OK
}
```
- Non-blocking socket returns EAGAIN when no data is ready
- This is normal, not an error
- We'll try again when epoll notifies us

**nread == 0 check:**
```c
else if (nread == 0) {
    freeClient(c);  // Client disconnected
}
```
- read() returns 0 when client closes connection (EOF)
- Must clean up client resources
- Remove from event loop

**Why sdscat?**
- Binary-safe append
- Handles partial reads (client might send data in chunks)
- Buffer might already have partial command

**Reference:** networking.c pattern, ADR-001, ADR-002

</details>

---

## 🛠️ Hands-On Exercises

### Exercise 1: Implement PING Command

**Difficulty:** ⭐⭐☆☆☆
**Time:** 30 minutes
**Prerequisites:** Phase 1.1-1.4 complete

**Task:** Implement a complete PING command handler

**Starting point:**

```c
void pingCommand(client *c) {
    // TODO: Send "+PONG\r\n" response

}
```

**Expected behavior:**

```bash
$ telnet localhost 6379
*1\r\n$4\r\nPING\r\n
+PONG\r\n
```

**Hints:**
- Use `addReply(c, shared.pong)` or
- Use `addReplyBulk(c, "PONG")`
- Check `networking.c` for `addReply*` functions

**Test:**
```bash
echo -e '*1\r\n$4\r\nPING\r\n' | nc localhost 6379
# Should output: +PONG\r\n
```

---

### Exercise 2: Add ECHO Command

**Difficulty:** ⭐⭐⭐☆☆
**Time:** 1 hour
**Prerequisites:** Exercise 1 complete

**Task:** Implement ECHO command that returns the argument

**Signature:**
```c
void echoCommand(client *c);
```

**Expected behavior:**
```redis
> ECHO "hello"
"hello"

> ECHO "hello world"
"hello world"
```

**Requirements:**
1. Must accept exactly 1 argument
2. Return error if wrong argument count
3. Return the argument as bulk string

**Test cases:**
```c
// Valid
ECHO "test" → "test"
ECHO "hello world" → "hello world"

// Invalid
ECHO → Error: wrong number of arguments
ECHO "a" "b" → Error: wrong number of arguments
```

**Hints:**
```c
void echoCommand(client *c) {
    // Check: c->argc == 2 (command + 1 arg)
    if (c->argc != 2) {
        addReplyError(c, "wrong number of arguments for 'echo' command");
        return;
    }

    // c->argv[0] is "ECHO"
    // c->argv[1] is the argument
    addReplyBulk(c, c->argv[1]);
}
```

---

### Exercise 3: Debug a Protocol Parsing Bug

**Difficulty:** ⭐⭐⭐⭐☆
**Time:** 1-2 hours

**Scenario:** A bug was introduced in the RESP parser. It crashes when receiving this input:

```
*2\r\n$3\r\nGET\r\n$3\r\nkey\r\n*1\r\n$4\r\nPING\r\n
```

(This is a pipelined request: GET key + PING)

**Your task:**
1. Reproduce the crash
2. Find the root cause
3. Fix the bug
4. Add a test to prevent regression

**Debugging tools:**
```bash
# Run under GDB
gdb ./mini-redis-server
(gdb) run
# Trigger crash
(gdb) backtrace

# Or use Valgrind
valgrind --leak-check=full ./mini-redis-server

# Send test input
echo -e '*2\r\n$3\r\nGET\r\n$3\r\nkey\r\n*1\r\n$4\r\nPING\r\n' | nc localhost 6379
```

**Common issues to check:**
- Buffer boundary handling
- Partial message handling
- Query buffer consumption after command execution

---

### Exercise 4: Performance Testing

**Difficulty:** ⭐⭐⭐☆☆
**Time:** 1 hour

**Task:** Measure and optimize event loop performance

**Step 1: Baseline**
```bash
# Install redis-benchmark
apt-get install redis-tools

# Benchmark PING
redis-benchmark -t ping -n 100000 -c 50
```

**Expected results:**
- Mini-Redis: ~5,000-10,000 requests/sec
- Real Redis: ~50,000-100,000 requests/sec

**Step 2: Profile**
```bash
# Run with perf
perf record -g ./mini-redis-server
# Run benchmark
redis-benchmark -t ping -n 10000
# Stop server (Ctrl+C)
perf report
```

**Questions to answer:**
1. What function takes the most CPU time?
2. Is the bottleneck in networking, parsing, or execution?
3. How can you optimize the hot path?

**Step 3: Optimize**

Ideas to try:
- Reduce malloc calls
- Optimize SDS operations
- Better buffer management
- Profiling-guided optimization

**Goal:** Reach 15,000 req/sec (3x baseline)

---

## 📊 Comparative Analysis

### Mini-Redis vs Real Redis

| Aspect | Mini-Redis | Real Redis | Notes |
|--------|-----------|------------|-------|
| **Lines of Code** | | | |
| Event loop | ~200 | 511 | We skip kqueue/evport/select |
| Networking | ~300 | 5,208 | We skip pipelining, pub/sub |
| SDS | ~300 | 1,560 | We use single header type |
| **Features** | | | |
| Concurrency | Single-threaded | Single-threaded (I/O threads in 6.0+) | Same model |
| Event backends | epoll only | epoll, kqueue, evport, select | Linux-focused |
| Protocol | RESP2 | RESP2 + RESP3 | Simplified |
| **Performance** | | | |
| PING latency | ~0.1-1ms | ~0.05ms | 2-20x slower (acceptable) |
| Throughput | ~10k req/s | ~100k req/s | 10x slower (learning focus) |
| Memory/client | ~500 bytes | ~100 bytes | More overhead (simpler code) |

**Key insight:** We're ~10x slower but that's OK! Focus is learning, not production.

---

## 🔍 Deep Dive: Event Loop Execution

Let's trace a complete request through the system:

### Step-by-Step: PING Request

```
1. Client connects
   ├─ accept() returns new fd
   ├─ createClient(fd)
   └─ aeCreateFileEvent(fd, AE_READABLE, readQueryFromClient)

2. Client sends: *1\r\n$4\r\nPING\r\n
   ├─ epoll_wait() returns (fd readable)
   ├─ Call readQueryFromClient(fd)
   │  ├─ read(fd, buf, 4096) → "*1\r\n$4\r\nPING\r\n"
   │  ├─ sdscatlen(c->querybuf, buf, n)
   │  └─ processInputBuffer(c)
   │     ├─ Parse RESP: Found complete message
   │     ├─ Create argc=1, argv=["PING"]
   │     └─ processCommand(c)
   │        ├─ Lookup "PING" in command table
   │        ├─ Call pingCommand(c)
   │        │  └─ addReply(c, "+PONG\r\n")
   │        │     └─ Append to c->reply buffer
   │        └─ aeCreateFileEvent(fd, AE_WRITABLE, sendReplyToClient)
   │
3. Next event loop iteration
   ├─ epoll_wait() returns (fd writable)
   ├─ Call sendReplyToClient(fd)
   │  ├─ write(fd, c->reply, len) → "+PONG\r\n"
   │  ├─ Sent successfully
   │  └─ aeDeleteFileEvent(fd, AE_WRITABLE)
   │
4. Ready for next command
   └─ Still monitoring AE_READABLE
```

**Trace this yourself:**
1. Add printf() at each step
2. Connect with telnet
3. Send PING
4. Watch the flow!

---

## 📈 Performance Deep Dive

### Where is the CPU time spent?

Profile with `perf`:

```bash
perf record -g ./mini-redis-server
redis-benchmark -t ping -n 10000
perf report
```

**Expected hotspots:**

1. **Syscalls (60-70%)**
   - `epoll_wait()`: Waiting for events
   - `read()`/`write()`: Network I/O
   - This is normal! I/O-bound system

2. **Protocol parsing (10-15%)**
   - `processMultibulkBuffer()`
   - String scanning
   - Optimization: Faster parsers

3. **Memory management (5-10%)**
   - `malloc()`/`free()`
   - `sdsnewlen()`, `sdsfree()`
   - Optimization: Object pooling

4. **Command execution (5-10%)**
   - `processCommand()`
   - Command lookup
   - Handler execution

**How does Redis optimize?**
- Object pooling (reuse allocations)
- Faster RESP parser
- I/O threading (6.0+)
- Better data structures

---

## ✅ Completion Checklist

Before moving to Phase 2, ensure you can:

### Conceptual

- [ ] Explain event loop vs threading models
- [ ] Describe how epoll works
- [ ] Parse RESP protocol by hand
- [ ] Explain why Redis is single-threaded
- [ ] Describe SDS advantages over C strings

### Practical

- [ ] Event loop handles 1000+ concurrent connections
- [ ] PING command works via redis-cli
- [ ] ECHO command implemented
- [ ] Server doesn't crash on malformed input
- [ ] Graceful shutdown works (Ctrl+C)

### Code Quality

- [ ] Code compiles without warnings
- [ ] Valgrind reports no memory leaks
- [ ] Unit tests pass
- [ ] Can connect with telnet and send commands
- [ ] Latency < 1ms for PING

### Performance

- [ ] Can handle 5,000+ req/sec for PING
- [ ] CPU usage near 0% when idle
- [ ] Memory usage stable (no leaks)

---

## 🎓 Further Learning

### Read These Redis Source Files

Now that you've built Phase 1, read the real implementations:

1. **Event loop:** `/home/user/redis/src/ae.c`
   - Compare your implementation
   - Note the additional backends
   - See production error handling

2. **Networking:** `/home/user/redis/src/networking.c`
   - More complex buffering
   - Pipelining support
   - Pub/Sub integration

3. **SDS:** `/home/user/redis/src/sds.c`
   - Five header types (memory optimization)
   - More helper functions
   - Growth strategies

### Recommended Reading

**Articles:**
- "The C10K Problem" - Dan Kegel (why event loops exist)
- "Redis Internals" - Redis documentation
- Antirez's blog posts on architecture

**Books:**
- "UNIX Network Programming, Vol 1" - Stevens (Chapter on I/O multiplexing)
- "The Linux Programming Interface" - Kerrisk (epoll chapter)

**Papers:**
- "The Design and Implementation of the Reactor Pattern" - Schmidt
- "Event-driven Architecture" - Various

---

## 🐛 Common Issues & Solutions

### Issue 1: "Address already in use"

**Symptom:**
```
Error: bind: Address already in use
```

**Cause:** Previous server instance still running or in TIME_WAIT

**Solution:**
```bash
# Kill previous instance
killall mini-redis-server

# Or use SO_REUSEADDR
int yes = 1;
setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes));
```

---

### Issue 2: "Too many open files"

**Symptom:**
```
Error: accept: Too many open files
```

**Cause:** File descriptor limit too low

**Solution:**
```bash
# Check limit
ulimit -n

# Increase (temporary)
ulimit -n 10000

# Or in code: setrlimit(RLIMIT_NOFILE, ...)
```

---

### Issue 3: Protocol parsing fails

**Symptom:** Server can't parse commands from redis-cli

**Debug:**
```bash
# Enable protocol debugging
redis-cli --verbose

# Or capture with tcpdump
tcpdump -i lo -A port 6379

# Or print raw bytes
hexdump -C < input.txt
```

---

## 📊 Benchmark Results

Record your results:

```
Mini-Redis Phase 1 Benchmark Results
=====================================
System: [Your system info]
Date: [Today's date]

PING Command:
  Requests/sec: _______
  Latency p50:  _______
  Latency p99:  _______

Memory:
  Idle:         _______ KB
  1000 clients: _______ KB
  Per client:   _______ bytes

CPU (idle):     _______  %
```

**Compare with Redis:**
```bash
redis-benchmark -t ping -n 100000 -c 50 -q
```

---

## 🚀 Next Steps

Congratulations on completing Phase 1! You now have:
- ✅ Working event loop
- ✅ Network server
- ✅ RESP protocol parser
- ✅ Basic command infrastructure

**Phase 2 Preview:** Data Structures

Next, we'll implement:
- Hash table (dict.c)
- Redis object system
- String commands (GET/SET/INCR)
- Database layer

**Get ready to dive into the core of Redis!** 🎯

---

*You've just built the networking foundation of Redis. The hard part (understanding event loops) is done. From here, it's "just" implementing commands!*

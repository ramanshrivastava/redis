# ADR-001: Event Loop Design (ae.c)

**Status:** Accepted
**Date:** 2025-01-16
**Phase:** 1.2
**Redis Reference:** `/home/user/redis/src/ae.c:1-511`
**Related Docs:** HISTORICAL_TIMELINE.md (Redis 1.0)

---

## Context

We need an I/O multiplexing mechanism to handle multiple client connections efficiently without using threads. The server must handle:

- Multiple simultaneous client connections (potentially thousands)
- Socket read/write events (when data is available)
- Time-based events (periodic tasks like expiring keys, background saves)
- Low latency requirements (sub-millisecond response times)

**Constraints:**
- Single-threaded model (for simplicity and correctness)
- Non-blocking I/O (never wait on a single client)
- Cross-platform eventually (Linux first, then BSD/macOS)

---

## Decision

Implement a simple event-driven architecture called **"ae"** (A simple Event-driven programming library), based on Redis's original design.

### Core Components

```c
// Event types
#define AE_READABLE 1
#define AE_WRITABLE 2

// File event - handles socket I/O
typedef struct aeFileEvent {
    int mask;              // AE_READABLE | AE_WRITABLE
    aeFileProc *rfileProc; // Read callback
    aeFileProc *wfileProc; // Write callback
    void *clientData;      // User data
} aeFileEvent;

// Time event - handles periodic tasks
typedef struct aeTimeEvent {
    long long id;              // Event ID
    long when_sec;             // When to fire (seconds)
    long when_ms;              // When to fire (milliseconds)
    aeTimeProc *timeProc;      // Callback
    void *clientData;          // User data
    struct aeTimeEvent *next;  // Linked list
} aeTimeEvent;

// Main event loop structure
typedef struct aeEventLoop {
    int maxfd;                 // Highest file descriptor
    int setsize;               // Max number of file descriptors
    long long timeEventNextId; // Next time event ID
    aeFileEvent *events;       // Array of file events
    aeFiredEvent *fired;       // Array of fired events
    aeTimeEvent *timeEventHead; // Linked list of time events
    int stop;                  // Stop flag
    void *apidata;             // Platform-specific data (epoll/kqueue)
    aeBeforeSleepProc *beforesleep; // Called before aeApiPoll
} aeEventLoop;
```

### Key Functions

```c
// Create event loop
aeEventLoop *aeCreateEventLoop(int setsize);

// Register file event (socket)
int aeCreateFileEvent(aeEventLoop *eventLoop, int fd, int mask,
                      aeFileProc *proc, void *clientData);

// Register time event
long long aeCreateTimeEvent(aeEventLoop *eventLoop, long long milliseconds,
                            aeTimeProc *proc, void *clientData,
                            aeEventFinalizerProc *finalizerProc);

// Main event loop
void aeMain(aeEventLoop *eventLoop);

// Process events (called in main loop)
int aeProcessEvents(aeEventLoop *eventLoop, int flags);
```

### Platform-Specific I/O Multiplexing

We'll use **epoll** on Linux (most common deployment):

```c
// ae_epoll.c
typedef struct aeApiState {
    int epfd;                    // epoll file descriptor
    struct epoll_event *events;  // Event array
} aeApiState;

static int aeApiPoll(aeEventLoop *eventLoop, struct timeval *tvp) {
    aeApiState *state = eventLoop->apidata;
    int numevents = epoll_wait(state->epfd, state->events,
                               eventLoop->setsize,
                               tvp ? (tvp->tv_sec*1000 + tvp->tv_usec/1000) : -1);

    for (int j = 0; j < numevents; j++) {
        struct epoll_event *e = state->events + j;
        int fd = e->data.fd;
        int mask = 0;

        if (e->events & EPOLLIN) mask |= AE_READABLE;
        if (e->events & EPOLLOUT) mask |= AE_WRITABLE;

        eventLoop->fired[j].fd = fd;
        eventLoop->fired[j].mask = mask;
    }

    return numevents;
}
```

---

## Rationale

### Why This Approach?

1. **Non-blocking I/O**: Never wait on a slow client
   - epoll provides edge-triggered or level-triggered notifications
   - Server can handle thousands of connections with low overhead

2. **Single-threaded**: Simplicity and correctness
   - No locking, no race conditions
   - Easier debugging
   - Predictable performance

3. **Separation of concerns**: File events vs time events
   - Clean abstraction
   - Easy to add new event types
   - Platform independence through API layer

4. **Low overhead**: Direct system calls, minimal copying
   - epoll is O(1) for most operations
   - No malloc in hot path
   - Cache-friendly data structures

### Why Not Threads?

**Alternative A: Thread-per-connection**
- ❌ High memory overhead (stack per thread)
- ❌ Context switching cost
- ❌ Complexity: locks, race conditions
- ❌ Doesn't scale to 10k+ connections (C10K problem)

**Alternative B: Thread pool**
- ❌ Locking around shared data structures
- ❌ Unpredictable latency
- ❌ More complex codebase
- ❌ Harder debugging

**Why Single-Threaded Won:**
> "Redis is not CPU-bound, it's I/O-bound. A single thread is almost always enough." - antirez

### Why Not select()?

**Alternative: Use select() instead of epoll**
- ❌ O(n) where n = total file descriptors
- ❌ Limited to 1024 FDs (FD_SETSIZE)
- ❌ Must copy fd_set each call
- ✅ More portable (works on all Unix)

**Decision:** Use epoll for performance, fall back to select if needed later

---

## Redis Comparison

### What Redis Does

**Redis Implementation** (`/home/user/redis/src/ae.c`):

```c
// Redis supports multiple backends
#ifdef HAVE_EVPORT
#include "ae_evport.c"  // Solaris
#else
    #ifdef HAVE_EPOLL
    #include "ae_epoll.c"   // Linux
    #else
        #ifdef HAVE_KQUEUE
        #include "ae_kqueue.c"  // BSD/macOS
        #else
        #include "ae_select.c"  // Fallback
        #endif
    #endif
#endif
```

**Why multiple backends?**
- Cross-platform support
- Use best available mechanism
- Compile-time selection

**Redis Event Loop** (~511 lines total):
- Handles 10,000+ clients per instance
- Sub-millisecond latency
- Used unchanged since Redis 1.0 (2009)!

### What We're Doing Differently

**Our Simplifications:**

1. **Linux-only initially**: Just epoll
   - Reason: Most production Redis runs on Linux
   - Benefit: Less code, easier to understand
   - Future: Add kqueue for macOS learning

2. **Simpler time events**: Linked list instead of priority queue
   - Reason: Redis has few time events (< 10 typically)
   - Benefit: Easier to implement and debug
   - Trade-off: O(n) instead of O(log n), but n is tiny

3. **No before/after sleep hooks initially**
   - Reason: Advanced optimization
   - Future: Add in Phase 5 for learning

**Code Size Comparison:**
- Redis ae.c: 511 lines (with all backends)
- Our ae.c: ~200 lines (epoll only)

---

## Historical Evolution

### Redis 0.100 (March 2009): Birth of ae

**Original Design:**
```c
// antirez's first event loop
// Simple but effective
// Based on his earlier projects
```

**Why "ae"?**
- Stands for "A simple Event-driven programming library"
- Extracted from earlier work
- Designed for simplicity, not feature-richness

### Redis 1.0 (September 2009): Stabilization

- Added kqueue support (BSD)
- Optimized epoll usage
- Made production-ready

### Redis 2.0-7.0 (2010-2022): Barely Changed!

**Remarkable fact:** ae.c is almost the same as 2009!

**Why?**
- Got it right the first time
- Simple designs are robust
- "If it ain't broke, don't fix it"

### Redis 6.0 (May 2020): I/O Threading

**Major Change:**
- Still single-threaded for command execution
- I/O (read/write) can use threads
- Event loop unchanged - threading layer above it

**Our Learning:**
- Core event loop design was so good it survived 11 years unchanged
- Even with threading, the event model persists

---

## Trade-offs

### Benefits

✅ **Performance**: Handle 10k+ connections with low CPU
✅ **Simplicity**: Single-threaded, no locking
✅ **Latency**: Predictable, sub-millisecond
✅ **Debuggability**: Easy to trace execution
✅ **Scalability**: Linear scaling with network bandwidth

### Limitations

❌ **CPU-bound operations block everything**
   - Example: Slow Lua script blocks all clients
   - Mitigation: Keep operations fast, use BGSAVE for slow tasks

❌ **Single core utilization**
   - Can't use multiple CPU cores (until Redis 6.0 I/O threads)
   - Mitigation: Run multiple Redis instances

❌ **Platform-specific code needed for best performance**
   - epoll (Linux), kqueue (BSD), etc.
   - Mitigation: We start with epoll, add others later

---

## Learning Outcomes

After implementing this commit, you should understand:

1. **Event-driven programming**
   - How event loops work
   - Difference between file and time events
   - Non-blocking I/O concepts

2. **System programming**
   - epoll/kqueue APIs
   - File descriptor management
   - Select/poll/epoll comparison

3. **Redis architecture**
   - Why single-threaded?
   - How does it handle many clients?
   - Where's the CPU time spent?

4. **Performance trade-offs**
   - When threads help/hurt
   - I/O vs CPU bound
   - Latency vs throughput

---

## References

### Redis Source
- `/home/user/redis/src/ae.c` - Main event loop (511 lines)
- `/home/user/redis/src/ae.h` - Public API
- `/home/user/redis/src/ae_epoll.c` - epoll implementation (132 lines)
- `/home/user/redis/src/ae_kqueue.c` - kqueue implementation (163 lines)

### Documentation
- [Redis Event Library](https://redis.io/docs/reference/internals/event-library/)
- [epoll man page](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [The C10K Problem](http://www.kegel.com/c10k.html) - Why event loops exist

### Historical
- [antirez's blog on event loop](http://antirez.com/)
- First commit: March 2009, Redis 0.100

### Academic
- "The Design and Implementation of the Reactor Pattern" - Douglas Schmidt
- "UNIX Network Programming, Volume 1" - W. Richard Stevens (Chapter on I/O multiplexing)

---

## Exercises

### Exercise 1: Implement Basic Event Loop (Guided)

**Task:** Implement `aeCreateEventLoop()` and `aeCreateFileEvent()`

**Difficulty:** ⭐⭐☆☆☆
**Time:** 1 hour

**Steps:**
1. Allocate `aeEventLoop` structure
2. Initialize events array
3. Call `aeApiCreate()` to setup epoll
4. Register a socket with epoll

**Hints:**
```c
aeEventLoop *aeCreateEventLoop(int setsize) {
    aeEventLoop *eventLoop = malloc(sizeof(*eventLoop));

    eventLoop->events = calloc(setsize, sizeof(aeFileEvent));
    eventLoop->fired = calloc(setsize, sizeof(aeFiredEvent));
    eventLoop->setsize = setsize;
    eventLoop->maxfd = -1;

    // Platform-specific initialization
    if (aeApiCreate(eventLoop) == -1) goto err;

    return eventLoop;
err:
    // Cleanup
}
```

### Exercise 2: Add Time Event Support

**Task:** Implement periodic time events

**Difficulty:** ⭐⭐⭐☆☆
**Time:** 2 hours

**Goal:** Support `aeCreateTimeEvent()` and execute callbacks at intervals

**Test:**
```c
// Should print "Tick!" every second
long long timerCallback(struct aeEventLoop *eventLoop,
                        long long id, void *clientData) {
    printf("Tick!\n");
    return 1000; // Reschedule in 1000ms
}

aeCreateTimeEvent(eventLoop, 1000, timerCallback, NULL, NULL);
```

### Exercise 3: Debug Event Loop Bottleneck

**Task:** We've introduced a performance bug. Find and fix it!

**Difficulty:** ⭐⭐⭐⭐☆
**Time:** 1 hour

**Symptoms:**
- Server handles only 100 req/sec (should be 10k+)
- CPU usage is low
- Latency is high

**Hints:**
- Check how events are processed
- Look at the epoll timeout
- Is something blocking?

---

## Success Criteria

✅ Event loop can handle 1000+ simultaneous connections
✅ Latency < 1ms for simple operations
✅ No busy-waiting (CPU near 0% when idle)
✅ Time events fire at correct intervals (±10ms accuracy)
✅ Code is readable and well-commented

---

## Next Steps

After completing this ADR:
1. Implement the event loop
2. Write unit tests
3. Benchmark against simple server (using threads)
4. Read Redis `ae.c` to compare implementation
5. Move to ADR-002: Networking Layer

---

*This ADR captures 15+ years of event loop wisdom. The design is simple because it's been refined through millions of production hours.*

**Remember:** Simple, working code beats complex, perfect code. Antirez got this right in 2009, and it still works today! 🚀

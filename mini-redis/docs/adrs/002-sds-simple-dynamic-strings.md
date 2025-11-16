# ADR-002: Simple Dynamic Strings (SDS)

**Status:** Accepted
**Date:** 2025-01-16
**Phase:** 1.1
**Redis Reference:** `/home/user/redis/src/sds.c:1-1560`
**Related Docs:** HISTORICAL_TIMELINE.md (Redis 0.100)

---

## Context

Redis needs a string library that is:
- **Memory-safe**: No buffer overflows
- **Binary-safe**: Can store any byte value (including '\0')
- **Efficient**: O(1) length, fast concatenation
- **Compatible**: Works with C string functions where possible
- **Measurable**: Know memory usage precisely

**Problems with C strings (`char *`):**

```c
// Problem 1: Length is O(n)
strlen("hello");  // Must scan entire string

// Problem 2: Not binary-safe
char buf[] = "hello\0world";  // "world" is inaccessible

// Problem 3: Buffer overflow prone
char buf[5];
strcpy(buf, "hello world");  // BOOM! Overflow

// Problem 4: Expensive concatenation
strcat(s1, s2);  // O(n) to find end of s1

// Problem 5: Can't know allocation size
char *s = malloc(100);
strcpy(s, "hi");
// How much free space? Unknown!
```

**Requirements:**
- Must store binary data (Redis values can be images, serialized data, etc.)
- Must have O(1) length
- Must prevent buffer overflows
- Must track allocation size
- Must be compatible with printf("%s", sds)

---

## Decision

Implement **SDS (Simple Dynamic String)** - Redis's custom string type.

### Core Design

**Key Insight:** Store metadata *before* the string pointer!

```c
// Traditional approach (metadata after):
struct string {
    size_t len;
    char *data;  // Separate allocation
};

// SDS approach (metadata before):
struct sdshdr {
    size_t len;    // String length
    size_t alloc;  // Allocated space (excluding header and null term)
    char buf[];    // Flexible array member - actual string data
};

// User gets pointer to buf[], not to struct!
typedef char *sds;
```

**Visual representation:**

```
Traditional string:
    [struct] -> [data]
    2 allocations

SDS string:
    [len|alloc|buf...]
    1 allocation

    User pointer (sds) points to buf
    ↓
    [4|8|h|e|l|l|o|\0|...|...]
     │ │ └─────────┘   └────┘
     │ │  used data    free space
     │ └─ allocation size
     └─── current length
```

### Implementation

```c
// Header definition
struct __attribute__ ((__packed__)) sdshdr {
    uint32_t len;        // Current string length
    uint32_t alloc;      // Allocated size (excluding header and '\0')
    unsigned char flags; // Type flags (for future use)
    char buf[];          // Actual string data
};

#define SDS_HDR_SIZE sizeof(struct sdshdr)
#define SDS_HDR(s) ((struct sdshdr *)((s) - SDS_HDR_SIZE))

// Get header from sds pointer
static inline size_t sdslen(const sds s) {
    return SDS_HDR(s)->len;
}

static inline size_t sdsavail(const sds s) {
    struct sdshdr *sh = SDS_HDR(s);
    return sh->alloc - sh->len;
}
```

### Key Functions

```c
// Create new SDS from C string
sds sdsnew(const char *init) {
    size_t initlen = (init == NULL) ? 0 : strlen(init);
    return sdsnewlen(init, initlen);
}

sds sdsnewlen(const void *init, size_t initlen) {
    struct sdshdr *sh;

    sh = malloc(SDS_HDR_SIZE + initlen + 1);  // +1 for '\0'
    if (sh == NULL) return NULL;

    sh->len = initlen;
    sh->alloc = initlen;

    if (initlen && init)
        memcpy(sh->buf, init, initlen);

    sh->buf[initlen] = '\0';  // Always null-terminate

    return (char*)sh->buf;  // Return pointer to buf, not struct!
}

// Free SDS
void sdsfree(sds s) {
    if (s == NULL) return;
    free(SDS_HDR(s));  // Free the header (which includes buf)
}

// Concatenate
sds sdscat(sds s, const char *t) {
    return sdscatlen(s, t, strlen(t));
}

sds sdscatlen(sds s, const void *t, size_t len) {
    size_t curlen = sdslen(s);

    // Make space if needed
    s = sdsMakeRoomFor(s, len);
    if (s == NULL) return NULL;

    memcpy(s + curlen, t, len);

    struct sdshdr *sh = SDS_HDR(s);
    sh->len = curlen + len;
    sh->buf[sh->len] = '\0';

    return s;
}

// Ensure space available (may reallocate)
sds sdsMakeRoomFor(sds s, size_t addlen) {
    struct sdshdr *sh = SDS_HDR(s);
    size_t free = sh->alloc - sh->len;

    if (free >= addlen) return s;  // Already have space

    size_t newlen = sh->len + addlen;

    // Growth strategy: double if < 1MB, else grow by 1MB
    if (newlen < SDS_MAX_PREALLOC)
        newlen *= 2;
    else
        newlen += SDS_MAX_PREALLOC;

    struct sdshdr *newsh = realloc(sh, SDS_HDR_SIZE + newlen + 1);
    if (newsh == NULL) return NULL;

    newsh->alloc = newlen;
    return newsh->buf;
}
```

---

## Rationale

### Why This Design?

**1. O(1) length instead of O(n)**

```c
// C string: O(n)
size_t len = strlen(s);  // Scans entire string

// SDS: O(1)
size_t len = sdslen(s);  // Just a field access
```

**Benefit:** Critical for Redis performance. Commands like `STRLEN`, `APPEND` need instant length.

---

**2. Binary-safe**

```c
// C string: Breaks at \0
char cstr[] = "hello\0world";
strlen(cstr);  // Returns 5, "world" is lost

// SDS: Stores length explicitly
sds s = sdsnewlen("hello\0world", 11);
sdslen(s);  // Returns 11, all data preserved
```

**Benefit:** Redis values can be JPEGs, protocol buffers, anything!

---

**3. Buffer overflow protection**

```c
// C string: Unsafe
char buf[10];
strcat(buf, very_long_string);  // OVERFLOW!

// SDS: Safe
sds s = sdsnew("hello");
s = sdscat(s, very_long_string);  // Automatically grows
```

**Benefit:** Impossible to overflow. `sdsMakeRoomFor()` ensures space.

---

**4. Free space tracking**

```c
// C string: Unknown
char *s = malloc(100);
strcpy(s, "hi");
// How much free space? No idea!

// SDS: Known
sds s = sdsnewlen("hi", 2);
size_t free = sdsavail(s);  // Exact free space
```

**Benefit:** Avoid unnecessary reallocations. Append operations can check if space exists.

---

**5. Compatible with C functions**

```c
sds s = sdsnew("hello");

// Works with printf!
printf("%s\n", s);

// Works with strcmp!
if (strcmp(s, "hello") == 0) { ... }

// Works with strlen! (but sdslen is O(1))
strlen(s);
```

**Benefit:** Can use existing C libraries while having SDS benefits.

---

### Alternative Approaches Considered

**Alternative A: Separate length field**

```c
struct string {
    size_t len;
    char *data;
};
```

❌ **Rejected because:**
- Two allocations instead of one (cache unfriendly)
- Can't use with printf("%s", str.data)
- More memory overhead
- Extra indirection on every access

---

**Alternative B: Use std::string or GLib GString**

❌ **Rejected because:**
- Not in C (Redis is pure C)
- More heavyweight
- Less control over allocations
- Redis needs exact memory accounting

---

**Alternative C: Always allocate exact size**

```c
// No pre-allocation, reallocate every time
sds s = sdsnew("hi");     // Allocate 2 bytes
s = sdscat(s, "!");       // Reallocate to 3 bytes
s = sdscat(s, "!");       // Reallocate to 4 bytes
```

❌ **Rejected because:**
- Too many reallocations
- Performance degrades with many appends
- APPEND command would be O(n²)

**Our approach:** Pre-allocate using doubling strategy

---

## Redis Comparison

### What Redis Does (2009-2016)

**Redis 1.0-3.2 Implementation:**

```c
struct sdshdr {
    unsigned int len;
    unsigned int free;  // Free space
    char buf[];
};
```

Simple and elegant. Used for years.

---

### What Redis Does (2017+)

**Redis 4.0+ Evolution:** 5 different header types!

```c
struct __attribute__ ((__packed__)) sdshdr5 {
    unsigned char flags; /* 3 lsb = type, 5 msb = length */
    char buf[];
};

struct __attribute__ ((__packed__)) sdshdr8 {
    uint8_t len;
    uint8_t alloc;
    unsigned char flags;
    char buf[];
};

struct __attribute__ ((__packed__)) sdshdr16 {
    uint16_t len;
    uint16_t alloc;
    unsigned char flags;
    char buf[];
};

struct __attribute__ ((__packed__)) sdshdr32 {
    uint32_t len;
    uint32_t alloc;
    unsigned char flags;
    char buf[];
};

struct __attribute__ ((__packed__)) sdshdr64 {
    uint64_t len;
    uint64_t alloc;
    unsigned char flags;
    char buf[];
};
```

**Why?** Memory optimization!

```
For string "hi":
  sdshdr (old):   sizeof(uint32_t) * 2 = 8 bytes overhead
  sdshdr8 (new):  sizeof(uint8_t) * 2 + 1 = 3 bytes overhead

Savings: 5 bytes per small string
If 1 million small keys: ~5 MB saved!
```

---

### What We're Doing

**Our Mini-Redis:** Single type (like Redis 1.0-3.2)

```c
struct sdshdr {
    uint32_t len;
    uint32_t alloc;
    char buf[];
};
```

**Why simpler?**
- ✅ Easier to understand
- ✅ Easier to debug
- ✅ Good enough for learning
- ✅ Still gets core benefits (O(1), binary-safe, etc.)

**Code size:**
- Redis sds.c: ~1560 lines (with 5 types)
- Our sds.c: ~300 lines (single type)

---

## Historical Evolution

### Redis 0.100 (March 2009): Birth of SDS

**Why was SDS created?**
- antirez needed binary-safe strings
- C strings were inadequate
- Wanted O(1) length for performance

**Original implementation:** Very similar to what we're building!

---

### Redis 1.0 (September 2009): Refined

- Added pre-allocation strategy
- Optimized growth heuristics
- Stable API

---

### Redis 2.0-3.2 (2010-2016): Unchanged

**Remarkable:** SDS barely changed for 7 years!
- Same structure
- Same API
- Same performance

**Lesson:** Simple, correct designs last.

---

### Redis 4.0 (July 2017): Memory Optimization

**New challenge:** Memory efficiency for small strings

**Analysis:**
```
Redis dataset:
- 70% of strings < 32 bytes
- Header was 8 bytes (25% overhead for 32-byte string!)
- Millions of keys = significant waste
```

**Solution:** Multiple header sizes

**Impact:**
- ~5-10% memory savings on typical workloads
- Complexity increased (now 5 types)
- Trade-off worth it for production

---

### Redis 5.0-7.0 (2018-2022): Further refinements

- Minor optimizations
- Bug fixes
- API additions

---

## Trade-offs

### Benefits

✅ **Performance:**
- O(1) length
- O(1) free space check
- Efficient concatenation with pre-allocation

✅ **Safety:**
- No buffer overflows
- Binary-safe
- Explicit memory management

✅ **Memory efficiency:**
- Single allocation
- Exact usage tracking
- Growth strategy reduces reallocations

✅ **Compatibility:**
- Works with printf, strcmp, etc.
- Easy migration from char*

### Limitations

❌ **Memory overhead:**
- 8+ bytes per string (header)
- For very short strings (<4 bytes), overhead is high
- Mitigation: Redis 4.0 added sdshdr5/8

❌ **Reallocation can move string:**
```c
sds s = sdsnew("hi");
sds old_ptr = s;
s = sdscat(s, very_long_string);  // May reallocate
// old_ptr is now invalid!
```
- Must always use returned value
- Can't keep pointers to SDS

❌ **Not thread-safe:**
- Multiple threads modifying same SDS = undefined behavior
- Mitigation: Redis is single-threaded

---

## Learning Outcomes

After implementing this, you should understand:

1. **Memory layout techniques**
   - Flexible array members
   - Metadata before data pointer
   - Single vs multiple allocations

2. **String handling in systems programming**
   - Binary safety
   - Buffer management
   - Growth strategies

3. **Performance optimization**
   - O(1) operations
   - Pre-allocation strategies
   - Cache locality

4. **API design**
   - Returning pointers that may change
   - Backward compatibility
   - Safety vs performance

---

## References

### Redis Source
- `/home/user/redis/src/sds.c` - Implementation (~1560 lines)
- `/home/user/redis/src/sds.h` - Public API
- `/home/user/redis/src/sdsalloc.h` - Allocation macros

### Documentation
- [SDS Documentation](https://github.com/antirez/sds) - Standalone version
- [Redis Internals: SDS](https://redis.io/docs/reference/internals/sds/)

### Historical
- [antirez blog on SDS](http://antirez.com/)
- First implementation: Redis 0.100 (March 2009)
- Major refactor: Redis 4.0 (July 2017)

### Academic Context
- "Data Structures and Algorithms" - Classic flexible array member pattern
- "C Programming: A Modern Approach" - Flexible array members (C99)

---

## Exercises

### Exercise 1: Implement Core SDS (Guided)

**Task:** Implement `sdsnew()`, `sdsfree()`, `sdslen()`

**Difficulty:** ⭐⭐☆☆☆
**Time:** 1 hour

**Template:**

```c
sds sdsnewlen(const void *init, size_t initlen) {
    struct sdshdr *sh;

    // TODO: Allocate header + string + '\0'
    sh = malloc(/* ??? */);

    // TODO: Set len and alloc
    sh->len = /* ??? */;
    sh->alloc = /* ??? */;

    // TODO: Copy data
    if (initlen && init)
        memcpy(/* ??? */);

    // TODO: Null-terminate
    sh->buf[/* ??? */] = '\0';

    // TODO: Return pointer to buf
    return /* ??? */;
}
```

---

### Exercise 2: Implement sdscat()

**Task:** Implement string concatenation with growth

**Difficulty:** ⭐⭐⭐☆☆
**Time:** 2 hours

**Requirements:**
- Must handle reallocation
- Must return new pointer
- Must preserve null-termination

**Test:**
```c
sds s = sdsnew("hello");
s = sdscat(s, " ");
s = sdscat(s, "world");
assert(strcmp(s, "hello world") == 0);
assert(sdslen(s) == 11);
sdsfree(s);
```

---

### Exercise 3: Binary Safety Test

**Task:** Store and retrieve binary data

**Difficulty:** ⭐⭐☆☆☆
**Time:** 30 minutes

**Test:**
```c
char binary[] = {0x00, 0xFF, 0x00, 0xAA, 0x55};
sds s = sdsnewlen(binary, 5);

assert(sdslen(s) == 5);
assert(memcmp(s, binary, 5) == 0);

// This should work even with embedded nulls!
```

---

### Exercise 4: Performance Comparison

**Task:** Compare SDS vs C string performance

**Difficulty:** ⭐⭐⭐☆☆
**Time:** 1 hour

**Benchmark:**
```c
// C string concatenation
char buf[1000000];
buf[0] = '\0';
for (int i = 0; i < 100000; i++) {
    strcat(buf, "x");  // O(n) every time = O(n²) total!
}

// SDS concatenation
sds s = sdsempty();
for (int i = 0; i < 100000; i++) {
    s = sdscat(s, "x");  // O(1) amortized
}
```

**Measure:** Time both approaches. SDS should be ~1000x faster!

---

### Exercise 5: Memory Overhead Analysis

**Task:** Calculate memory overhead for different string sizes

**Difficulty:** ⭐⭐⭐⭐☆
**Time:** 1 hour

**Analysis:**
```
String: "hi" (2 bytes)
C string: 2 + 1 = 3 bytes (with '\0')
SDS: sizeof(sdshdr) + 2 + 1 = 11 bytes

Overhead: 8 bytes (267%!)

String: "a very long string..." (100 bytes)
C string: 101 bytes
SDS: 8 + 100 + 1 = 109 bytes

Overhead: 8 bytes (8%)

Question: At what string length is overhead acceptable (<10%)?
```

---

## Success Criteria

✅ Can store binary data (with '\0' bytes)
✅ O(1) length operation
✅ No buffer overflows possible
✅ Compatible with printf/strcmp
✅ Efficient concatenation (pre-allocation)
✅ Memory usage is trackable

---

## Next Steps

1. Implement SDS functions
2. Write comprehensive tests
3. Benchmark vs C strings
4. Read Redis sds.c to see optimizations
5. Move to ADR-003: Hash Table Design

---

*SDS is the foundation of Redis. Master this, and you understand how Redis achieves both safety and performance!* 🎯

**Remember:** Antirez designed SDS in 2009, and it's still used today (with refinements). Good design is timeless!

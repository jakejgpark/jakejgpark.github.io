---
title: Cache Coherence Write Update vs. Write Invalidate
date: 2026-11-26
tags:
  - ComputerArchitecture
  - MemoryHierarchy
  - Cache
  - CacheMemory
  - Cache-Coherence
---
## Cache Coherence Method
In the previous post, we explored [[An At-a-Glance Guide to Memory Hierarchy|Memory Hierarchy]] and learned how caches allow us to access data more quickly.

However, introducing caches also brings an important challenge that we need to consider.

Caching data means creating an additional copy of the same data. Previously, the data existed only in main memory. But now, it also exists in a cache, where it can be accessed much more quickly.

**What happens, then, if one of these copies is modified?**
Different copies of the same data may end up holding different values. If these copies are not properly managed, a processor may unintentionally access stale data and produce incorrect results in the end.

This problem becomes more important in multiprocessor systems since each processor has its own private cache. In such systems, multiple processors can access and modify copies of the same data.

To address this cache coherence problem, there are two fundamental approaches:

- Write Update
- Write Invalidate

**(TBD)**
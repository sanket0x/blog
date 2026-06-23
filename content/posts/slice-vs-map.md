---
title: "When O(1) Loses to O(n)"
date: 2026-06-23
slug: "slice-vs-map"
description: "A benchmark that settles slice vs map lookup in Go. Spoiler: Big-O doesn't tell the whole story at small n."
summary: "A benchmark that settles slice vs map lookup in Go. Spoiler: Big-O doesn't tell the whole story at small n."
categories: ["golang"]
draft: false
---

I had a list of five elements. Fixed, known at compile time, never changing. A function checked whether a value existed in that list, and it ran on every incoming request.

The instinct was immediate: `map[int]struct{}`. What better than O(1) for a hot-path lookup? Then the second thought: five elements. Does the map even have time to justify its overhead before the slice is already done scanning?

I didn't want an opinion. I wanted numbers.

---

## The Benchmark

A sorted slice `[0, 1, ..., n-1]` and a `map[int]struct{}` with the same keys. Two lookup scenarios:

- **Random target**: linear scan stops at a random position (~n/2 steps on average) vs a map hash
- **Worst case (highest target)**: linear scan traverses all n elements vs the same map hash

n grows logarithmically from 1 to 1,000,000.

```go
func benchmark(n int) Result {
    slice := make([]int, n)
    for i := range slice {
        slice[i] = i
    }

    m := make(map[int]struct{}, n)
    for i := 0; i < n; i++ {
        m[i] = struct{}{}
    }

    target := rand.Intn(n)
    highest := n - 1

    sliceRandNs := measureNsPerOp(n, func() {
        _ = slices.Contains(slice, target)
    })

    mapRandNs := measureNsPerOp(n, func() {
        _ = m[target]
    })

    // ... same for highest target
    return Result{N: n, SliceRandNs: sliceRandNs, MapRandNs: mapRandNs, ...}
}
```

`measureNsPerOp` runs each operation millions of times and divides total elapsed nanoseconds by iteration count. Nothing fancy. No `testing.B` ceremony, just a tight loop and a clock.

---

## The Numbers

```
n         Slice(rand)     Map(rand)       Slice(high)     Map(high)
────────────────────────────────────────────────────────────────────
1         1.2ns           2.0ns           0.9ns           1.7ns
5         0.8ns           1.7ns           1.6ns           2.8ns
10        0.8ns           3.3ns           3.3ns           3.1ns
20        5.4ns           3.0ns           5.5ns           3.5ns
50        0.8ns           2.9ns           12.4ns          2.9ns
100       25.0ns          3.0ns           29.6ns          2.9ns
1K        47.2ns          3.0ns           233.0ns         3.0ns
10K       162.8ns         2.9ns           2.3µs           3.2ns
100K      19.3µs          4.2ns           22.0µs          3.3ns
1M        33.9µs          5.8ns           224.6µs         9.6ns
```

```
    n ^
   1M │          m  M                                            s          S
      │
 100K │       Mm                                              sS
      │
  10K │      mM                     s             S
      │
   1K │       M              s        S
      │
  100 │      Mm          sS
   50 │s     M       S
   20 │       M  S
   10 │s      M
    5 │s  m  M
      │
    1 │Ss  M
      └──────────────────────────────────────────────────────────────────────>
       0.8ns      6.6ns       53.4ns     430.2ns     3.5µs     27.9µs     224.6µs
                                         time (log scale) →

  s = Slice lookup (random target, ~n/2 steps avg)
  S = Slice lookup (highest target, n steps — worst case)
  m = Map lookup (random target, O(1))
  M = Map lookup (highest target, O(1))
```

Map stays flat. Slice grows linearly. But look at the left side of the graph: at n=5, the slice finishes in **0.8ns** while the map takes **1.7ns**. The map doesn't pull ahead until somewhere around n=20.

---

## Why

A map lookup isn't free. The runtime hashes the key, finds the right bucket, and compares. Even for a simple integer key, that work floors at about **3ns** regardless of map size.

A slice scan does none of that. It walks contiguous memory, comparing each element. The CPU prefetcher loves sequential access. At n=5, that's five comparisons across 40 bytes of cache-hot memory. By the time the map has finished hashing, the slice is already done.

The crossover sits around **n=10-20** for the average case. For worst case (scanning the entire slice), it's roughly the same range. By n=100, the slice is 7-10x slower. By n=1K, it's 40-80x slower. The O(n) catches up fast once n has room to grow.

But for our original problem, five elements, fixed list, high-frequency lookups, the slice was the right call. Not because it was architecturally cleaner or simpler to maintain. Because it was literally faster.

---

Big-O notation describes growth, not cost. It tells you what happens as n approaches infinity. It says nothing about n=5. 

At small scale, the constants dominate: hash overhead, cache locality, pointer indirection, branch prediction. These are the forces that actually determine whether your hot path takes 1ns or 3ns.

The next time you reach for a map because "O(1) beats O(n)," ask yourself how big n actually is. You might be optimizing for an asymptote you'll never reach.

{{< gist id="13f25f0b40df7783ed3450e533306b23" >}}

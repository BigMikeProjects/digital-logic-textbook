In this course, memory has meant flip-flops: a D flip-flop holds one bit, and a register holds a few. A real digital system such as a laptop uses several very different kinds of memory, stacked in levels. This topic is a map of those levels, why there are several of them instead of one, and the idea that lets a stack of slow, large memories behave almost like a single fast one.

## The Memory Pyramid

The levels are usually drawn as a pyramid. A narrow box at the top holds very little but answers almost instantly; each level below holds far more and takes far longer. Reading the pyramid's width as both "how much it stores" and "how long it takes" gives the whole picture at a glance. The numbers below are typical for a laptop, rounded, and meant as a mental scale rather than a specification:

| Level | Built from | Where it is | Typical size | Typical access time |
|---|---|---|:-:|:-:|
| Registers | flip-flops | inside the processor | about 1 KB | 0.3 ns |
| Cache | static RAM (SRAM) | on the processor chip | about 1–32 MB | about 3 ns |
| Main memory | dynamic RAM (DRAM) | separate chips | about 16 GB | about 80 ns |
| Storage | flash (an SSD) | a separate drive | about 1 TB | about 80 µs |
| Cloud storage | data centers | over the internet | as much as you rent | about 50 ms |

**Registers** are flip-flops inside the processor, exactly the kind built in this course: one clock cycle away, but only a kilobyte or so. **Cache** is static RAM on the processor chip, typically split into levels named L1, L2 and L3 that run from about 1 ns to about 10 ns; 3 ns is a representative middle. **Main memory** is dynamic RAM. A DRAM cell is smaller than an SRAM cell, so DRAM packs far more bits onto a chip, which is why main memory is measured in gigabytes; it is also slower. How the two kinds of cell work is the subject of **Static versus Dynamic Memory**. **Storage** today usually means a solid-state drive built from flash memory: a terabyte, but a thousand times slower again. At the bottom, **cloud storage** offers essentially unlimited space, at the cost of a network round trip of tens of milliseconds.

The trade-off runs in both directions. Going up the pyramid, memory is faster, smaller and more expensive per bit. Going down, it is bigger, cheaper per bit and slower. No single technology is fast, large and cheap all at once, which is why computers stack several.

The pyramid also splits by what survives the power switch. Registers, cache and main memory are **volatile**: they lose their contents when the power goes off, and the operating system has to reload main memory at every start. Storage and cloud storage are **nonvolatile** and keep their data. Flash, the nonvolatile memory in an SSD, is covered in **Nonvolatile Memory: ROM and Flash**.

## How Far Away Each Level Is

The access times span more than eight powers of ten, from 0.3 ns to 50 ms, so they are plotted on a log scale where each grid line is ten times the one before. Even so, nanoseconds and milliseconds are hard to feel. Rescaling helps: suppose a register access took one second, and stretch every other time by the same factor, $1 / 0.3\ \text{ns}$.

| Level | Access time | If a register access took 1 s |
|---|:-:|:-:|
| Registers | 0.3 ns | 1 second |
| Cache | 3 ns | 10 seconds |
| Main memory | 80 ns | 4.4 minutes |
| Storage (SSD) | 80 µs | 3 days |
| Hard disk (spinning platters) | 8 ms | 10 months |
| Cloud storage | 50 ms | 5.3 years |

On that scale, a trip to main memory is a coffee break and a trip to the cloud takes longer than a four-year degree. The older spinning hard disk, with its moving mechanical parts, sits at ten months, which is a large part of why SSDs replaced it.

## Locality: Why Caching Works

If every access went all the way to main memory, the processor would spend most of its time waiting. The fix is to keep copies of the data in use close to the registers, in the cache. That works because programs are predictable in two ways, together called **locality**. Data near something just used is likely to be used next (a loop that reads `a[4]` will soon want `a[5]`), and data used once is likely to be used again (the same loop may run twice).

Here is a deliberately simple example. A loop adds up sixteen numbers, `a[0]` through `a[15]`, and then does it a second time. The numbers start in main memory and the cache starts empty. When the cache misses, it loads not just the one word but a **block** of four neighboring words.

| Access | `a[0]` | `a[1]`–`a[3]` | `a[4]` | `a[5]`–`a[7]` | `a[8]` | `a[9]`–`a[11]` | `a[12]` | `a[13]`–`a[15]` |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| First pass | miss | hit | miss | hit | miss | hit | miss | hit |
| Second pass | hit | hit | hit | hit | hit | hit | hit | hit |

On the first pass, `a[0]` is not in the cache, so it is a **miss**: the cache fetches the block `a[0]`–`a[3]` from main memory, and the next three accesses are **hits**. The same happens at `a[4]`, `a[8]` and `a[12]`, so the first pass has 4 misses and 12 hits, a **hit rate** of $12/16 = 75\%$. On the second pass all four blocks are already in the cache, so all sixteen accesses hit. Across both passes the hit rate is $28/32 = 87.5\%$.

The same idea works between every pair of levels. A file opened from cloud storage is copied to the SSD; after that, opening it again costs SSD time instead of a network round trip, and the parts in use move further up into main memory and cache.

## Average Access Time

A hit costs the cache's access time; a miss costs the trip to the level below. With a hit rate $h$, the **average access time** is

$$t_{\mathrm{avg}} = t_{\mathrm{hit}} + (1 - h)\, t_{\mathrm{penalty}},$$

the hit time plus the miss rate times the miss penalty. With the typical numbers above, a 3 ns cache in front of an 80 ns main memory, this is $t_{\mathrm{avg}} = 3 + (1 - h) \times 80$ ns:

| Hit rate $h$ | Miss rate | Average access time | Faster than 80 ns by |
|:-:|:-:|:-:|:-:|
| 75% | 25% | 23 ns | 3.5× |
| 87.5% | 12.5% | 13 ns | 6.2× |
| 95% | 5% | 7 ns | 11.4× |
| 99% | 1% | 3.8 ns | 21.1× |

At the first pass's 75% hit rate, $3 + 0.25 \times 80 = 23$ ns. At the two-pass rate of 87.5%, the miss penalty is the same but it is paid half as often, giving 13 ns. Real caches, running real programs with strong locality, hit far more often still: at 99%, the average is 3.8 ns. The memory then behaves almost like a cache that is as large as main memory, which is the whole point of the hierarchy.

## Key Takeaways

- Computers stack several memories in a hierarchy: registers, cache, main memory, storage and cloud storage.
- Up the pyramid is faster, smaller and more expensive per bit; down is bigger, cheaper per bit and slower.
- Registers are flip-flops, cache is SRAM and main memory is DRAM; these three are volatile, while storage and the cloud keep their data.
- Access times span more than eight powers of ten: if a register access took one second, main memory would take 4.4 minutes and the cloud 5.3 years.
- Caches work because of locality: neighbors of recently used data, and the same data again, are likely to be needed next.
- Average access time = hit time + miss rate × miss penalty, so a high hit rate gives near-cache speed with main memory's size.

## Review Questions

**1. Which level of the memory hierarchy is built from the same flip-flops used in this course?**

A) Cache\
B) Registers\
C) Main memory\
D) Storage

**2. Your laptop loses power without warning. Which data survives?**

A) The contents of the registers\
B) The contents of the cache\
C) The contents of main memory\
D) The files on the SSD

**3. If a register access took one second, main memory (80 ns, against 0.3 ns for a register) would take about how long?**

A) 27 seconds\
B) 4.4 minutes\
C) 3 days\
D) 10 months

**4. A loop reads 32 words, `a[0]` through `a[31]`, once. The cache starts empty and loads blocks of 4 words on each miss. What is the hit rate?**

A) 25%\
B) 50%\
C) 75%\
D) 87.5%

**5. A cache has a 3 ns hit time and an 80 ns miss penalty. What is the average access time at a 90% hit rate?**

A) 8 ns\
B) 11 ns\
C) 10.7 ns\
D) 83 ns

**6. Why does a block of neighboring words get loaded on a miss?**

A) Main memory can only be read in blocks of exactly four words\
B) Data near something just used is likely to be used next\
C) It makes the cache nonvolatile\
D) It lowers the miss penalty to zero

## Answer Explanations

**1. B.** Registers are flip-flops inside the processor, the same storage element built in this course. Cache (A) is SRAM, main memory (C) is DRAM, and storage (D) is flash.

**2. D.** Storage is nonvolatile, so the SSD keeps its files. Registers (A), cache (B) and main memory (C) are volatile and lose their contents when the power goes off.

**3. B.** Every time is stretched by $1 / 0.3$ ns, so main memory takes $80 / 0.3 = 266.7$ seconds, about 4.4 minutes. 27 seconds (A) is the ratio of main memory to cache read as seconds, 3 days (C) is the SSD, and 10 months (D) is a spinning hard disk.

**4. C.** Each block of four words costs one miss and then three hits, so the hit rate is $3/4 = 75\%$, whatever the length of the loop. With only one pass there is no second pass to raise it to 87.5% (D).

**5. B.** $t_{\mathrm{avg}} = 3 + (1 - 0.9) \times 80 = 3 + 8 = 11$ ns. Answer A is the miss term alone; D adds the full penalty as if every access missed.

**6. B.** Locality: a program that just used `a[4]` is likely to want `a[5]` next, so loading the neighbors turns the next few accesses into hits. The block size is a design choice, not a limit of main memory (A); it has nothing to do with volatility (C); and a miss still pays the full penalty (D).

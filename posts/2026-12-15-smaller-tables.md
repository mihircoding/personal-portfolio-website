---
title: "Chapter 20: Paging: Smaller Tables"
date: 2026-12-15
tags: [os]
summary: "Why linear page tables are too big, combining segmentation and paging, huge pages (THP and hugetlbfs), multi-level page tables, and inverted page tables."
---
## 20.1

Linear page tables take so much memory → for hundreds of processes the load adds up.

1 solution is larger page size → this results in waste within pages → internal fragmentation.

Multiple page sizes makes OS virtual memory manager

## 20.2

Combining segmentation + paging tables.

Base register is used to point to physical address of page.

Bounds register is used to point to end of page table.

Each process has 3 page tables.

```figure
seg-vpn-offset
A 32-bit virtual address with a 2-bit segment, 18-bit VPN and 12-bit offset. Based on OSTEP Section 20.2.
```

The space between heap and stack no longer needs page table entries.

### Notes from Low Latency Optimization from HRT

Huge pages on x86 64 bit CPUs are typically 2MiB and 1GiB.

x86 CPUs come with TLB of about 1500-2000 entries per core.

So (TLB) 2000 * 4KiB (size of page) ≈ 8MiB memory.

Huge page allocation can be difficult → the OS has to find 512 contiguous 4KiB pages to support 1 2MiB page.

Transparent huge pages → OS will replace backing of huge processes with huge pages when necessary.

Linux has 2 THP modes:

1. Always → most memory allocated by programs can be backed.
2. madvise → deciding which memory to allocate by kernel using madvise system.

Hugetlbfs → specific pool of huge pages.

↳ Min size is preallocated; max size is hard upper limit.

Memory in hugetlbfs pools must be requested by programs not OS.

Hugetlbfs will by default reserve pages in its pool during allocation.

Rule of thumb → don't use hugetlbfs in a process that spawns child.

Allocation → comes through anonymous memory → high performance memory allocators (jemalloc, mimalloc) support 2MiB pages.

## 20.3

Multi level page tables → increase complexity for higher performance.

```figure
multi-level
A linear page table next to a multi-level page table for the same address space. Based on OSTEP Figure 20.3.
```

Advantages over single linear page table:

1. Only allocates page table space with proportion to address space.
2. Each portion of the page table fits neatly in page (easier for OS).

Negative:

1. Uses more space on TLB miss → cause 2 loads, of page directory and the PTE.

## 20.4

Inverted page tables → single page table that has entry for each physical page of a system.

↳ Entry tells us which process is using the page.

Use a hash table to index.

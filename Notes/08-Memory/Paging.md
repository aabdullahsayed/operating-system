# Paging

## What is it?
The mechanism virtual memory uses under the hood: physical RAM and virtual address space are both divided into fixed-size chunks called **pages** (typically 4KB), and the OS maintains a **page table** mapping virtual pages to physical page frames.

## Why care?
Explains "page faults," why memory access patterns affect performance (cache/TLB locality), and how the OS can run programs bigger than physical RAM.

## Key terms
- **Page**: fixed-size chunk of virtual memory (commonly 4KB).
- **Frame**: fixed-size chunk of physical RAM (same size as a page).
- **Page Table**: per-process mapping of virtual pages → physical frames.
- **Page Fault**: when a process accesses a page not currently in RAM — the OS must load it from disk (or handle it as an invalid access → segfault).

## Types of page faults
1. **Minor fault**: page exists in RAM already but isn't mapped in this process's page table yet (e.g., shared libraries) — cheap, just update the table.
2. **Major fault**: page must be loaded from disk (e.g., swapped-out memory) — expensive, involves disk I/O.

```bash
/usr/bin/time -v ./myprogram   # shows "Major/Minor page faults" in the output
```

## Demand paging
Instead of loading an entire program into RAM at startup, the OS loads pages **only when accessed** ("on demand") — this is why large programs can start quickly even if they're bigger than available RAM; unused parts simply never get paged in.

## Thrashing
When a system has too little RAM for its active processes, it spends more time paging data in/out from disk than doing actual work — performance collapses. This is why "add more RAM" is often the fix for a sluggish, swap-heavy server.
```bash
vmstat 1     # watch "si"/"so" (swap in/out) columns — high, sustained values = thrashing
```

## Practical example
A server running many containers with memory limits set too low will constantly page-fault and swap, causing latency spikes — right-sizing memory limits (via monitoring `major faults` and swap usage) is a real production tuning task.

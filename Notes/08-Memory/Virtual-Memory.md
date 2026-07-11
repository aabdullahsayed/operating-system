# Virtual Memory

## What is it?
An abstraction where each process believes it has its own large, contiguous, private memory space — even though physical RAM is shared and fragmented across many processes. The OS + CPU's Memory Management Unit (MMU) translate **virtual addresses** (what your program sees) to **physical addresses** (actual RAM location).

## Why care?
Explains memory isolation between processes (why one program can't read another's memory), enables running programs larger than physical RAM (via paging to disk), and is foundational to understanding `Paging.md` and `Segmentation.md`.

## Why virtual memory exists
1. **Isolation/Security**: process A can't accidentally (or maliciously) read/write process B's memory — each process only sees its own virtual address space.
2. **Simplicity**: every process can assume it starts at address 0 and has a huge contiguous space, regardless of how fragmented physical RAM actually is.
3. **Overcommit**: total virtual memory across all processes can exceed physical RAM — inactive pages get swapped to disk.

## The translation process
```
Virtual Address (what your code uses)
        ↓  (MMU + page table lookup)
Physical Address (actual location in RAM)
```
This translation happens on **every single memory access**, made fast via a hardware cache called the **TLB** (Translation Lookaside Buffer).

## Checking a process's virtual memory
```bash
cat /proc/<pid>/maps      # see the virtual memory layout of a running process
pmap <pid>                 # summary of memory mappings
```

## Practical example
Two separate Python processes can both have a variable at the exact same virtual address, pointing to completely different physical RAM — this is why one process crashing (segfault) doesn't corrupt another's memory.

# Segmentation

## What is it?
An older/alternative memory management scheme (compared to paging) that divides a process's memory into logically meaningful, **variable-sized segments** — e.g., code segment, data segment, stack segment — rather than fixed-size pages.

## Why care?
Explains executable file layout (ELF sections), and is worth knowing to contrast with paging (most exam/interview questions compare the two).

## Segments in a typical process
| Segment | Contains |
|---|---|
| **Text/Code** | compiled instructions (read-only, executable) |
| **Data** | initialized global/static variables |
| **BSS** | uninitialized global/static variables (zeroed at startup) |
| **Heap** | dynamically allocated memory |
| **Stack** | function call frames, local variables |

You can literally see these in a compiled binary:
```bash
size myprogram          # shows text/data/bss sizes
objdump -h myprogram | head -20    # detailed section headers
```

## Paging vs Segmentation
| | Paging | Segmentation |
|---|---|---|
| Unit size | Fixed (e.g., 4KB) | Variable (logical unit) |
| Fragmentation | Internal (wasted space within a page) | External (gaps between segments) |
| Maps to | Physical frames | Logical program structure |
| Modern usage | Used by essentially all modern OSes | Mostly historical; modern x86-64 uses paging almost exclusively, though segment registers still exist in limited form |

## Modern reality
Most modern systems (Linux, Windows on x86-64) use **paging** as the primary mechanism; pure segmentation is largely a legacy/textbook concept today, though the *conceptual* segments (text/data/bss/heap/stack) still describe how a process's address space is logically organized, and paging is applied on top of that layout.

## Practical example
When you get a **segmentation fault** ("segfault"), the name comes from this history — it means your program tried to access memory outside its valid segments/pages (e.g., dereferencing a null or freed pointer).

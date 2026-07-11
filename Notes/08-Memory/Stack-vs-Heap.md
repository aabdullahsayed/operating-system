# Stack vs Heap

## What is it?
Two different regions of a process's memory, used for different kinds of data with very different lifetime and performance characteristics.

## Why care?
Explains stack overflow errors, why some allocations are fast and others aren't, and is one of the most commonly asked interview questions across all languages.

## Stack
- Stores: local variables, function parameters, return addresses.
- **LIFO** (last in, first out) — grows/shrinks automatically as functions are called/return.
- **Fast**: allocation is just moving a pointer.
- **Fixed size**: set at thread creation (commonly 1–8MB); exceeding it → **stack overflow**.
- **Automatically freed** when the function returns.

```c
void foo() {
    int x = 5;        // on the stack — freed automatically when foo() returns
}
```

## Heap
- Stores: dynamically allocated data (`malloc`/`new` in C/C++, objects in Java/Python/C#).
- **Manually managed** (C/C++) or **garbage collected** (Java, Python, C#, JS).
- **Slower** than stack (allocator has to find free space).
- **Size limited by available RAM**, not a fixed per-thread limit.
- Data **persists** until explicitly freed or garbage collected — can be accessed from anywhere with a valid reference, unlike stack data which vanishes on function return.

```c
void foo() {
    int* x = malloc(sizeof(int));   // on the heap — must call free(x) manually or it LEAKS
    *x = 5;
    free(x);
}
```

## Recursion and stack overflow (classic bug)
```python
def infinite_recursion(n):
    return infinite_recursion(n + 1)   # never returns → stack keeps growing → crash

infinite_recursion(0)
# RecursionError: maximum recursion depth exceeded
```
Each function call pushes a new "stack frame" — with no base case, the stack fills up and overflows.

## Quick comparison
| | Stack | Heap |
|---|---|---|
| Speed | Fast | Slower |
| Size | Small, fixed per thread | Large, RAM-limited |
| Lifetime | Function scope | Manual/GC-managed |
| Managed by | Automatic (compiler) | Manual or Garbage Collector |
| Common bug | Stack overflow (deep/infinite recursion) | Memory leak (forgetting to free) |

# Deadlock Detection

## What is it?
Instead of preventing deadlock upfront, some systems **allow it to potentially happen** and instead periodically check for it, then recover (e.g., by killing/rolling back one of the deadlocked transactions).

## Why care?
This is exactly how production databases (PostgreSQL, MySQL) handle deadlocks — they don't prevent all possible lock orderings (too restrictive for real workloads); instead they detect cycles and abort one transaction.

## Resource Allocation Graph
Model the system as a graph:
- Nodes = processes and resources
- Edge `P → R` = process P is requesting resource R
- Edge `R → P` = resource R is currently held by process P

**A cycle in this graph = deadlock** (when each resource has only one instance).

```
P1 → R1 → P2 → R2 → P1     ← cycle! deadlock.
```

## Detecting cycles (algorithm outline)
Standard graph cycle detection (DFS-based): if during a depth-first traversal you revisit a node that's still "in progress" (on the current DFS stack), you've found a cycle.

## Real-world example: PostgreSQL
PostgreSQL runs periodic deadlock detection. When it finds a cycle among waiting transactions, it picks one transaction as the "victim," aborts it (rolls back), and lets the others proceed. Your application then gets an error like:
```
ERROR: deadlock detected
DETAIL: Process 1234 waits for ShareLock on transaction 5678; blocked by process 5678.
```
**Practical takeaway**: your app code should catch this specific error and retry the transaction — deadlock victims are expected and recoverable, not a sign of corruption.

## Checking for deadlocks yourself
```bash
# Linux: check for processes stuck in "D" (uninterruptible sleep) state
ps aux | awk '$8 ~ /D/'
```
For thread deadlocks in a running Java process:
```bash
jstack <pid>   # look for "Found one Java-level deadlock" in output
```

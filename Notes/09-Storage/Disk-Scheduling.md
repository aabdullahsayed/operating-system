# Disk Scheduling

## What is it?
When multiple I/O requests are queued for a disk, the OS must decide the **order** to service them — similar in spirit to CPU scheduling (`05-CPU-Scheduling`), but optimizing for disk head movement (HDDs) or queue depth (SSDs).

## Why care?
Explains why HDDs are slow for random access but decent for sequential reads, and why database/storage engines are designed around these access patterns (e.g., why B-trees favor sequential-ish access, why log-structured storage engines exist).

## Algorithms (mostly historical/HDD-focused, but conceptually important)
| Algorithm | How it works |
|---|---|
| **FCFS** | Service requests in arrival order — simple but can cause long seek times zig-zagging across the disk |
| **SSTF** (Shortest Seek Time First) | Always service the closest request next — reduces total seek time, but can starve far-away requests |
| **SCAN** ("elevator algorithm") | Disk head moves in one direction, servicing requests along the way, then reverses — like an elevator |
| **C-SCAN** | Like SCAN, but only services requests in one direction, then jumps back to the start — more uniform wait times |

## Why this matters less for SSDs
SSDs have **no moving parts** (no disk head to physically move), so seek time is near-zero and mostly irrelevant. Modern Linux systems use the **`none`/`noop`** or **`mq-deadline`** I/O scheduler for SSDs/NVMe instead of the old elevator-style algorithms designed for spinning disks.

```bash
cat /sys/block/sda/queue/scheduler    # see current I/O scheduler for a disk
```

## Practical relevance today
Even though you rarely tune this directly, the underlying lesson persists in software design: **sequential I/O is much faster than random I/O**, even on SSDs (though the gap is smaller than HDDs). This is why:
- Databases use write-ahead logs (append-only, sequential writes) for durability.
- Log-structured merge trees (LSM trees, used by Cassandra, RocksDB, LevelDB) favor sequential writes over in-place random updates.

## Practical example
Explains why `SELECT * FROM table ORDER BY indexed_column` can be much faster than an unordered scan touching random disk locations — even with SSDs, sequential access patterns benefit from prefetching and reduced overhead.

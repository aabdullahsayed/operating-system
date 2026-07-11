# Banker's Algorithm

## What is it?
A **deadlock avoidance** algorithm (not prevention, not detection) — before granting a resource request, it simulates: "if I grant this, could the system still reach a state where everyone can finish?" If yes ("safe state"), grant it. If no ("unsafe state"), make the process wait.

## Why care?
It's a classic OS theory topic (often asked in interviews/exams) even though it's rarely implemented directly in real production code (too much overhead — needs to know max resource needs upfront, which is unrealistic for most apps).

## Core idea
- Track: **Available** resources, **Allocation** (what each process currently holds), **Max** (max each process might ever need).
- Compute **Need = Max − Allocation** for each process.
- Before granting a request, simulate: pretend to grant it, then check if there's *some* order in which all processes could still finish given available resources. If yes → safe, grant it. If no → deny/delay.

## Worked example
3 processes, 1 resource type, 10 total units available.
| Process | Allocation | Max | Need |
|---|---|---|---|
| P0 | 3 | 7 | 4 |
| P1 | 2 | 4 | 2 |
| P2 | 2 | 6 | 4 |

Total allocated = 3+2+2 = 7, so **Available = 10 − 7 = 3**.

**Check safety**: can any process finish with only 3 available?
- P1 needs 2, we have 3 → P1 can finish. Release its 2 → Available = 3+2 = 5.
- P0 needs 4, we have 5 → P0 can finish. Release its 3 → Available = 5+3 = 8.
- P2 needs 4, we have 8 → P2 can finish.

**Safe sequence found: P1 → P0 → P2** → system is in a safe state.

## When a request would be unsafe
If P2 requested 2 more units (would need Allocation=4, Need=2) while Available was only 3, simulate granting it: Available drops to 1. Check if any process could finish with 1 available — if none can, that's an **unsafe state**, so the algorithm **denies the request** even though enough total resources technically exist, because granting it could lead to deadlock later.

## Practical relevance
Rarely coded directly today (needs upfront knowledge of max resource needs, unrealistic for most real apps), but it's the conceptual foundation for understanding "safe state" reasoning — useful when designing resource pools (e.g., connection pool sizing, capacity planning).

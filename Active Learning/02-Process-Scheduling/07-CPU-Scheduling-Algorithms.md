# CPU Scheduling Algorithms

## 🎯 Learning Goal
Compare major CPU scheduling algorithms and know when each is used.

---

## 📖 Core Idea
CPU scheduling algorithms decide the **order** in which Ready processes get CPU time.

| Algorithm | Idea | Pros | Cons |
|---|---|---|---|
| **FCFS** (First-Come-First-Served) | Runs processes in arrival order | Simple, fair in order | Convoy effect (short jobs stuck behind long ones) |
| **SJF** (Shortest Job First) | Picks the process with shortest burst time next | Minimizes avg waiting time | Needs to predict burst time; can starve long jobs |
| **Priority Scheduling** | Runs highest-priority process first | Reflects importance | Can starve low-priority processes |
| **Round Robin (RR)** | Each process gets a fixed time slice (quantum), then cycles | Fair, good for time-sharing | Performance depends heavily on quantum size |
| **Multilevel Queue** | Separate queues per process type (e.g., system vs user), each with own algorithm | Flexible for different workloads | Complex, can still starve lower queues |

---

## 🧠 Analogy
- **FCFS** = a single checkout line — first in line, first served, no matter how big your cart is.
- **SJF** = a "10 items or less" express line — quick shoppers go first.
- **Round Robin** = a barbershop giving everyone exactly 5 minutes, then moving to the next customer and looping back.
- **Priority** = VIP line at an airport.

---

## 🗺️ Worked Example (Try First, Then Check)
Processes with arrival time 0 and burst times: P1=6, P2=2, P3=8, P4=3 (all arrive at t=0).

**Try it yourself: compute average waiting time under FCFS (order P1,P2,P3,P4) before checking.**

<details>
<summary>🔎 FCFS Solution</summary>

- P1: waits 0, runs 0–6
- P2: waits 6, runs 6–8
- P3: waits 8, runs 8–16
- P4: waits 16, runs 16–19

Average waiting time = (0+6+8+16)/4 = **7.5**
</details>

**Now try SJF (shortest job first) ordering for the same processes.**

<details>
<summary>🔎 SJF Solution</summary>

Order by burst time: P2(2), P4(3), P1(6), P3(8)
- P2: waits 0
- P4: waits 2
- P1: waits 5
- P3: waits 11

Average waiting time = (0+2+5+11)/4 = **4.5** ← much better than FCFS!
</details>

---

## ✅ Active Recall
1. Which algorithm minimizes average waiting time (theoretically optimal, non-preemptive)?
2. What's the "convoy effect" and which algorithm suffers from it?
3. What's the trade-off with a very small time quantum in Round Robin?

<details>
<summary>🔎 Check your answers</summary>

1. SJF (Shortest Job First).
2. Short processes get stuck waiting behind one long process — happens in FCFS.
3. Too small a quantum causes excessive context switching overhead; too large makes RR behave like FCFS.
</details>

---

## ✍️ Fill in the Blanks
- ___________ scheduling can lead to starvation of long processes if short jobs keep arriving.
- Round Robin is especially suited for ___________ systems.
- ___________ is the simplest scheduling algorithm, based purely on arrival order.

<details>
<summary>Answers</summary>
SJF | time-sharing | FCFS
</details>

---

## ❓ Quick Self-Quiz
- True/False: Priority scheduling can starve low-priority processes indefinitely. → **True** (solved via [Aging](10-Starvation-and-Aging.md)).
- Which algorithm is used inside most multilevel queue systems for interactive processes? → Often **Round Robin**.

---

## 🔗 Connects To
- Previous: [Process Scheduler](06-Process-Scheduler.md)
- Next: [Preemptive vs Non-Preemptive](08-Preemptive-vs-Non-Preemptive.md)

## 📝 My Own Notes
> Redo the worked example above using Round Robin with quantum = 4, and compute average waiting time yourself:
>
> _____________________________________________

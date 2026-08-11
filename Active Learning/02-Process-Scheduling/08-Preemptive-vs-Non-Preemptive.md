# Preemptive vs Non-Preemptive Scheduling

## 🎯 Learning Goal
Classify scheduling algorithms as preemptive or non-preemptive and explain the trade-offs.

---

## 📖 Core Idea
| | Non-Preemptive | Preemptive |
|---|---|---|
| **Definition** | Once a process starts running, it keeps the CPU until it finishes or blocks (I/O) | The OS can forcibly take the CPU away from a running process |
| **Examples** | FCFS, SJF (non-preemptive version), Priority (non-preemptive) | Round Robin, SRTF (Shortest Remaining Time First), Priority (preemptive) |
| **Pros** | Simple, low overhead (fewer context switches) | Better responsiveness, fair for time-sharing |
| **Cons** | A long process can hog the CPU, bad for interactive systems | More overhead due to frequent context switching |

---

## 🧠 Analogy
- **Non-preemptive** = a customer at a counter who won't stop talking until fully done — everyone else waits, no matter how urgent their need is.
- **Preemptive** = a manager who can interrupt a conversation ("sorry, emergency, I need to jump to this next") and comes back to finish later.

---

## 🗺️ When Does Preemption Happen?
A running process can be preempted when:
1. A **higher-priority process** arrives.
2. Its **time quantum expires** (in Round Robin).
3. An **interrupt** occurs (e.g., I/O completion of another process).

---

## ✅ Active Recall
1. What's the core difference between preemptive and non-preemptive scheduling?
2. Name one preemptive and one non-preemptive algorithm.
3. Why might real-time systems prefer preemptive scheduling?

<details>
<summary>🔎 Check your answers</summary>

1. Preemptive scheduling can interrupt a running process before it finishes; non-preemptive cannot.
2. Preemptive: Round Robin / SRTF. Non-preemptive: FCFS / SJF (classic version).
3. Real-time systems need to guarantee that high-priority/urgent tasks get the CPU immediately, even interrupting a lower-priority task in progress.
</details>

---

## ✍️ Classify These
Mark each as (P)reemptive or (N)on-preemptive:
- a) FCFS → ___
- b) Round Robin → ___
- c) SRTF (Shortest Remaining Time First) → ___
- d) SJF (classic) → ___

<details>
<summary>Answers</summary>
a) N  b) P  c) P  d) N
</details>

---

## ❓ Quick Self-Quiz
- True/False: Preemptive scheduling always has more context-switch overhead than non-preemptive. → **True**, generally.
- True/False: Non-preemptive scheduling is better for hard real-time systems. → **False** — preemptive is usually needed to meet strict deadlines.

---

## 🔗 Connects To
- Previous: [CPU Scheduling Algorithms](07-CPU-Scheduling-Algorithms.md)
- Next: [Dispatcher vs Scheduler](09-Dispatcher-vs-Scheduler.md)

## 📝 My Own Notes
> Think of a real-life "preemption" you've experienced (someone interrupted your task for something urgent). Write it here and map it to the concept:
>
> _____________________________________________

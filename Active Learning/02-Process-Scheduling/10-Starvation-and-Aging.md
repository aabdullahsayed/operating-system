# Starvation and Aging

## 🎯 Learning Goal
Explain what starvation is, why it happens, and how aging solves it.

---

## 📖 Core Idea
**Starvation** occurs when a process **waits indefinitely** for CPU time because other (higher-priority or shorter) processes keep getting scheduled ahead of it.

- Common in **Priority Scheduling**: a low-priority process may never run if higher-priority processes keep arriving.
- Common in **SJF**: a long process may never run if short processes keep arriving.

**Aging** is the fix: the OS **gradually increases the priority** of a process the longer it waits, guaranteeing it will eventually become the highest priority and get scheduled.

---

## 🧠 Analogy
Starvation is like being at the **DMV** where staff always serve whoever "seems most urgent" — if urgent cases keep walking in, you (low priority) might wait forever. **Aging** = the DMV rule "the longer you've waited, the more urgent you're treated," so eventually you're guaranteed to be called.

---

## 🗺️ Mental Map
```
Process P (priority 1, waiting)
   time passes...
   time passes...          --> Priority slowly increases (aging)
   time passes...
   --> eventually priority becomes highest --> P finally gets scheduled
```

---

## ✅ Active Recall
1. Define starvation in one sentence.
2. Which scheduling algorithms are most prone to starvation?
3. How does aging prevent starvation?

<details>
<summary>🔎 Check your answers</summary>

1. Starvation is when a process waits indefinitely for CPU time because it's continually passed over in favor of other processes.
2. Priority Scheduling and SJF.
3. Aging increases a waiting process's priority over time, so eventually it becomes high enough priority to be scheduled — guaranteeing progress.
</details>

---

## ✍️ Fill in the Blanks
- Starvation happens most often in ___________ and ___________ scheduling.
- ___________ solves starvation by increasing priority over time.
- A process that never gets CPU time despite being ready is said to be ___________.

<details>
<summary>Answers</summary>
Priority Scheduling, SJF | Aging | starved
</details>

---

## ❓ Quick Self-Quiz
- True/False: Round Robin can suffer from starvation. → **False**, RR guarantees every process a turn within one cycle (bounded waiting).
- True/False: Aging permanently changes a process's original priority. → **False** (typically), it temporarily boosts effective priority based on wait time — implementation varies, but the concept is a *time-based adjustment*, not a permanent rewrite of assigned priority.

---

## 🔗 Connects To
- Previous: [Dispatcher vs Scheduler](09-Dispatcher-vs-Scheduler.md)
- Full section review: [Process Scheduling Overview](../02-Process-Scheduling/README.md)

## 📝 My Own Notes
> Think of a real-life example of "starvation" (e.g., always being skipped in a line) and how "aging" could fix it:
>
> _____________________________________________

---

## 🏁 Section Recap Quiz (All 10 Topics)
Try answering without notes:
1. What's a process's PCB used for?
2. What are the 5 process states?
3. What are the 3 types of schedulers?
4. Name 2 preemptive and 2 non-preemptive algorithms.
5. Scheduler vs Dispatcher — one sentence each.
6. How does aging prevent starvation?

<details>
<summary>🔎 Answers</summary>

1. Stores all metadata needed to manage/resume a process (PID, state, PC, registers, etc).
2. New, Ready, Running, Waiting, Terminated.
3. Long-term, Short-term, Medium-term.
4. Preemptive: Round Robin, SRTF. Non-preemptive: FCFS, SJF (classic).
5. Scheduler decides which process runs next; dispatcher performs the actual switch.
6. By gradually raising the priority of waiting processes until they're guaranteed to run.
</details>

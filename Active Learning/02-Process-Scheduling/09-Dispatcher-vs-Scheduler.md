# Dispatcher vs Scheduler

## 🎯 Learning Goal
Clearly separate what the **scheduler** decides from what the **dispatcher** does.

---

## 📖 Core Idea
These two are often confused, but they have distinct jobs:

| | Scheduler | Dispatcher |
|---|---|---|
| **Role** | Decides **which** process should run next (the "brain") | Actually **performs the switch** to that process (the "hands") |
| **Actions** | Selects from the Ready queue based on an algorithm (FCFS, RR, etc.) | Context switch, switch to user mode, jump to correct program counter |
| **Frequency** | Makes a decision | Executes that decision |
| **Overhead metric** | N/A directly | **Dispatch latency** — time taken to stop one process and start another |

---

## 🧠 Analogy
The **scheduler** is like a **restaurant host** deciding which waiting party gets the next open table. The **dispatcher** is the **waiter** who actually walks them to the table and gets them seated. The host's decision means nothing until the waiter executes it.

---

## 🗺️ Mental Map
```
Ready Queue --> [Scheduler picks P2] --> [Dispatcher performs the switch] --> P2 now Running
                     (decision)                  (action: context switch,
                                                   mode switch, jump to PC)
```

---

## ✅ Active Recall
1. What does the scheduler decide vs. what does the dispatcher do?
2. What is "dispatch latency"?
3. Which one is closer to "policy" and which is closer to "mechanism"?

<details>
<summary>🔎 Check your answers</summary>

1. Scheduler picks which process should run next; dispatcher actually switches the CPU to run it (saving/restoring context, switching mode, jumping to the right instruction).
2. The time it takes the dispatcher to stop one process and start another.
3. Scheduler = policy (which algorithm/decision). Dispatcher = mechanism (how the switch is physically carried out).
</details>

---

## ✍️ Fill in the Blanks
- The ___________ decides which process runs next; the ___________ makes it happen.
- Dispatch latency should be kept as ___________ as possible for efficiency.
- Switching the CPU from kernel mode back to user mode is part of the ___________'s job.

<details>
<summary>Answers</summary>
scheduler, dispatcher | low/small | dispatcher
</details>

---

## ❓ Quick Self-Quiz
- True/False: The scheduler physically performs the context switch. → **False**, the dispatcher does.
- True/False: Dispatch latency is a scheduling algorithm. → **False**, it's a performance metric/overhead.

---

## 🔗 Connects To
- Previous: [Preemptive vs Non-Preemptive](08-Preemptive-vs-Non-Preemptive.md)
- Next: [Starvation and Aging](10-Starvation-and-Aging.md)

## 📝 My Own Notes
> Write a one-line definition of scheduler and dispatcher in your own words (no peeking):
>
> Scheduler: _____________________________________________
> Dispatcher: _____________________________________________

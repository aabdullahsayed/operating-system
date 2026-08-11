# Process Scheduler

## 🎯 Learning Goal
Distinguish the three types of schedulers and what each one decides.

---

## 📖 Core Idea
A **scheduler** is the OS component that decides **which process gets which resource, and when**. There are three levels:

| Scheduler | Decides | Frequency |
|---|---|---|
| **Long-Term Scheduler** | Which jobs are admitted into the system (New → Ready) | Rare (controls degree of multiprogramming) |
| **Short-Term Scheduler (CPU Scheduler)** | Which Ready process runs next on the CPU | Very frequent (milliseconds) |
| **Medium-Term Scheduler** | Which processes get swapped out/in (suspended) to manage memory load | Occasional |

---

## 🧠 Analogy
- **Long-Term Scheduler** = the university admissions office — decides who gets *into* the program at all.
- **Short-Term Scheduler** = the classroom teacher deciding which student answers *right now*.
- **Medium-Term Scheduler** = a coach benching a tired player temporarily, not removing them from the team.

---

## 🗺️ Mental Map
```
Jobs (on disk) --[Long-Term]--> Ready Queue --[Short-Term]--> Running
                                    ^                              |
                                    |------[Medium-Term swap]------|
                                          (Suspended state)
```

---

## ✅ Active Recall
1. Which scheduler runs the most frequently?
2. What does the long-term scheduler control?
3. What's the purpose of the medium-term scheduler?

<details>
<summary>🔎 Check your answers</summary>

1. Short-term (CPU) scheduler.
2. The degree of multiprogramming — how many processes exist in the system at once.
3. To temporarily remove (swap out) processes from memory to reduce load, and bring them back later — balancing memory usage.
</details>

---

## ✍️ Fill in the Blanks
- The ___________ scheduler decides which Ready process gets the CPU next.
- The ___________ scheduler controls how many processes are admitted into the system.
- Swapping a process out of memory temporarily is handled by the ___________ scheduler.

<details>
<summary>Answers</summary>
short-term | long-term | medium-term
</details>

---

## ❓ Quick Self-Quiz
- True/False: The short-term scheduler runs only once per process. → **False**, it runs repeatedly, every time the CPU needs to pick a new process.
- Which scheduler is most relevant to CPU scheduling algorithms (FCFS, SJF, etc.)? → Short-term scheduler.

---

## 🔗 Connects To
- Previous: [Process States](05-Process-States.md)
- Next: [CPU Scheduling Algorithms](07-CPU-Scheduling-Algorithms.md)

## 📝 My Own Notes
> If your OS had unlimited RAM, which scheduler would become less important? Why?
>
> _____________________________________________

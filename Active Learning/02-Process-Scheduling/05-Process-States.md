# Process States

## 🎯 Learning Goal
Draw the process state diagram from memory and explain each transition.

---

## 📖 Core Idea
A process moves through a lifecycle of states as it executes:

| State | Meaning |
|---|---|
| **New** | Process is being created |
| **Ready** | Waiting for CPU, loaded in memory, could run anytime |
| **Running** | Currently executing on the CPU |
| **Waiting/Blocked** | Waiting for an event (I/O, resource) |
| **Terminated** | Finished execution |

### State Diagram
```
        admit           dispatch
 New ----------> Ready ----------> Running
                   ^                  |  \
                   |  I/O or event    |   \ exit
                   |  complete        |    v
                Waiting <-------------+   Terminated
                        (I/O or event wait)
```

---

## 🧠 Analogy
Think of a **queue at a bank**:
- **New** = you just walked in, not yet in line
- **Ready** = you're in line, waiting your turn
- **Running** = you're at the counter being served
- **Waiting** = the teller says "hold on, checking something" (you step aside but keep your spot conceptually)
- **Terminated** = your transaction is done, you leave

---

## ✅ Active Recall
1. Draw the 5-state diagram from memory before checking below.
2. What causes a transition from Running → Waiting?
3. Can a process go directly from Waiting to Running? Why or why not?

<details>
<summary>🔎 Check your answers</summary>

1. New → Ready → Running → (Waiting → Ready → Running loop) → Terminated.
2. The process requests something that isn't immediately available — e.g., I/O, a lock, or user input.
3. No — it must go back to Ready first; the scheduler decides when it actually gets the CPU again.
</details>

---

## ✍️ Fill in the Blanks
- A process enters ___________ state when it needs an I/O operation to complete.
- The transition from Ready to Running is done by the ___________.
- A process can only be ___________ once its work is fully done.

<details>
<summary>Answers</summary>
Waiting/Blocked | scheduler (dispatcher) | Terminated
</details>

---

## ❓ Quick Self-Quiz
- True/False: A process can jump directly from New to Running. → **False**, it must pass through Ready.
- What state is a process in while it's printing to a file? → **Waiting/Blocked**.

---

## 🔗 Connects To
- Previous: [Process Management Introduction](04-Process-Management-Introduction.md)
- Next: [Process Scheduler](06-Process-Scheduler.md)

## 📝 My Own Notes
> Trace the states of opening a web browser and it loading a page — write each state it passes through:
>
> _____________________________________________

# Process Table

## 🎯 Learning Goal
Explain what the Process Table is and how it relates to PCBs.

---

## 📖 Core Idea
The **Process Table** is a kernel data structure — essentially an **array/list of PCBs**, one entry per active process in the system. It's the OS's master directory of "who's currently running or waiting."

Each entry (row) = one process's PCB (or a pointer to it).

```
Process Table
--------------------------------------------------
| PID | State    | Priority | Pointer to PCB      |
--------------------------------------------------
| 101 | Running  | 5        | -> PCB_101          |
| 102 | Ready    | 3        | -> PCB_102          |
| 103 | Waiting  | 2        | -> PCB_103          |
--------------------------------------------------
```

The OS uses the process table to quickly find, schedule, and manage any process by its PID.

---

## 🧠 Analogy
If the PCB is a patient's individual chart, the **Process Table** is the **hospital's master patient registry/index** — a big list letting staff instantly look up any patient by ID and jump to their specific chart.

---

## ✅ Active Recall
1. What does each entry in the process table represent?
2. How is the process table related to the PCB?
3. Why is fast lookup by PID important?

<details>
<summary>🔎 Check your answers</summary>

1. One process — its identifying info and/or pointer to its PCB.
2. The process table is essentially a collection (list/array) of PCBs or pointers to them.
3. The scheduler and other OS routines constantly need to find/update process info quickly; without an indexed table, this would be slow.
</details>

---

## ✍️ Fill in the Blanks
- The process table can be thought of as a(n) ___________ of PCBs.
- Each row typically stores at least a ___________ and pointer to the ___________.
- The process table lives in ___________ space (user/kernel)?

<details>
<summary>Answers</summary>
array/list | PID, PCB | kernel
</details>

---

## ❓ Quick Self-Quiz
- True/False: There's a separate process table for every process. → **False**, there's one system-wide process table.
- What happens when a new process is created? → A new entry (PCB) is added to the process table.

---

## 🔗 Connects To
- Previous: [Process Control Block](02-Process-Control-Block.md)
- Next: [Process Management Introduction](04-Process-Management-Introduction.md)

## 📝 My Own Notes
> If you ran `ps aux` (Linux) or Task Manager, what columns resemble a process table? List 3:
>
> _____________________________________________

# Process Control Block (PCB)

## 🎯 Learning Goal
List the key fields of a PCB and explain why the OS needs it.

---

## 📖 Core Idea
The **Process Control Block (PCB)** is a data structure the OS keeps for **every process**, holding all information needed to manage and resume it. It's essentially the process's "ID card + medical record" from the OS's point of view.

### Typical PCB Fields
| Field | Purpose |
|---|---|
| **Process ID (PID)** | Unique identifier |
| **Process State** | New, Ready, Running, Waiting, Terminated |
| **Program Counter** | Address of next instruction to execute |
| **CPU Registers** | Saved register values (for context switch) |
| **Memory Management Info** | Base/limit registers, page tables |
| **Scheduling Info** | Priority, scheduling queue pointers |
| **I/O Status Info** | Open files, allocated devices |
| **Accounting Info** | CPU used, time limits |

---

## 🧠 Analogy
The PCB is like a **hospital patient's chart** — even if a nurse (CPU) steps away and comes back, the chart tells them exactly where treatment left off (program counter), the patient's vitals (registers), and their current status (state).

---

## 🗺️ Why It Matters — Context Switching
When the OS switches from Process A to Process B:
1. Save A's CPU state into A's PCB.
2. Load B's saved state from B's PCB into CPU.
3. Resume B exactly where it left off.

```
[Process A running] --switch--> [Save A's PCB] --> [Load B's PCB] --> [Process B running]
```

---

## ✅ Active Recall
1. What is stored in a PCB?
2. Why does the OS need to save the Program Counter?
3. What happens to a PCB when a process terminates?

<details>
<summary>🔎 Check your answers</summary>

1. PID, state, program counter, registers, memory info, scheduling info, I/O info, accounting info.
2. So that when the process resumes, execution continues from the correct next instruction instead of restarting.
3. It's typically removed/freed after any needed exit info (e.g., exit code) is collected by the parent process.
</details>

---

## ✍️ Fill in the Blanks
- The PCB stores the ___________ to know which instruction runs next.
- Saving and restoring PCB data during a switch is called a ___________.
- Each process has exactly ___________ PCB (how many?).

<details>
<summary>Answers</summary>
program counter | context switch | one
</details>

---

## ❓ Quick Self-Quiz
- True/False: The PCB is stored in user space, accessible by the process itself. → **False**, it's kernel data, not directly accessible by user code.
- Which field lets the OS resume a process exactly where it paused? → Program Counter + CPU Registers.

---

## 🔗 Connects To
- Previous: [Process Introduction](01-Process-Introduction.md)
- Next: [Process Table](03-Process-Table.md)

## 📝 My Own Notes
> Sketch a PCB with made-up values for PID, State, and Program Counter:
>
> _____________________________________________

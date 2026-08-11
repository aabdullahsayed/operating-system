# Process Introduction

## 🎯 Learning Goal
Define "process," distinguish it from a "program," and describe what a process consists of.

---

## 📖 Core Idea
A **program** is a passive set of instructions stored on disk (e.g., an `.exe` file). A **process** is an **active instance** of a program in execution — it has its own memory, state, and resources.

A process consists of:
- **Text/Code segment** — the program instructions
- **Data segment** — global/static variables
- **Heap** — dynamically allocated memory
- **Stack** — function calls, local variables
- **Process Control Block (PCB)** — metadata the OS uses to manage it (see next note)

---

## 🧠 Analogy
A **program** is a recipe in a cookbook. A **process** is you actually cooking that recipe right now — with your own ingredients (memory), your own pot (resources), and your own progress (state). Two people can cook the same recipe (program) at once as two different processes.

---

## 🗺️ Mental Map
```
Process Memory Layout (low → high address)
 -------------------------------------------------
| Text (code) | Data (globals) | Heap ↓ | ... | Stack ↑ |
 -------------------------------------------------
```

---

## ✅ Active Recall
1. What's the difference between a program and a process?
2. Name the four memory segments of a process.
3. Can two processes run from the same program? Give an example.

<details>
<summary>🔎 Check your answers</summary>

1. Program = static instructions on disk. Process = a running instance with its own memory and state.
2. Text, Data, Heap, Stack.
3. Yes — e.g., opening two Chrome windows creates two separate processes from the same program.
</details>

---

## ✍️ Fill in the Blanks
- The ___________ segment holds the actual instructions of a process.
- Dynamically allocated memory (e.g., via `malloc`) lives in the ___________.
- Function call frames and local variables live on the ___________.

<details>
<summary>Answers</summary>
text/code | heap | stack
</details>

---

## ❓ Quick Self-Quiz
- True/False: A program becomes a process only when it's loaded into memory and executed. → **True**.
- Does the stack grow upward or downward in most architectures? → Typically **downward** (toward lower addresses).

---

## 🔗 Connects To
- Previous section: [System Initialization](../01-Basics/05-System-Initialization.md)
- Next: [Process Control Block](02-Process-Control-Block.md)

## 📝 My Own Notes
> Open Task Manager / Activity Monitor and find 2 processes from the same program. Write them here:
>
> _____________________________________________

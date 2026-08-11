# Process Management — Introduction

## 🎯 Learning Goal
Describe the OS's core responsibilities in managing the lifecycle of processes.

---

## 📖 Core Idea
**Process management** is the set of OS activities involved in creating, scheduling, running, and terminating processes, while ensuring fair and efficient use of the CPU.

### Core Responsibilities
1. **Process Creation** — via system calls (e.g., `fork()`, `CreateProcess()`)
2. **Process Scheduling** — deciding which process runs next
3. **Process Synchronization** — coordinating processes that share resources
4. **Inter-Process Communication (IPC)** — letting processes exchange data
5. **Deadlock Handling** — preventing/resolving situations where processes wait forever
6. **Process Termination** — cleaning up resources when a process ends

---

## 🧠 Analogy
Process management is like being an **air traffic controller**: constantly creating flight plans (new processes), deciding takeoff order (scheduling), preventing collisions (synchronization), enabling communication between towers (IPC), and safely landing planes (termination) — all without crashes (deadlocks).

---

## 🗺️ Mental Map
```
        ┌───────────────┐
        │ Process Mgmt  │
        └───────────────┘
           /    |    \    \      \
      Create Schedule Sync  IPC  Terminate/Deadlock
```

---

## ✅ Active Recall
1. List the 6 core responsibilities of process management.
2. Why is synchronization needed if only one CPU exists?
3. What's an example of IPC?

<details>
<summary>🔎 Check your answers</summary>

1. Creation, Scheduling, Synchronization, IPC, Deadlock Handling, Termination.
2. Even with one CPU, multiple processes can be interrupted mid-operation while sharing data (e.g., a file or variable), causing race conditions — synchronization is still needed. Also relevant with multi-core CPUs running truly in parallel.
3. Pipes, message queues, shared memory, sockets.
</details>

---

## ✍️ Fill in the Blanks
- The system call typically used to create a new process in UNIX is ___________.
- A situation where two or more processes wait on each other forever is called a ___________.
- ___________ allows processes to exchange data with each other.

<details>
<summary>Answers</summary>
fork() | deadlock | IPC (Inter-Process Communication)
</details>

---

## ❓ Quick Self-Quiz
- True/False: Process management is only relevant on multi-core systems. → **False**, it's needed even with a single CPU core (time-sharing).

---

## 🔗 Connects To
- Previous: [Process Table](03-Process-Table.md)
- Next: [Process States](05-Process-States.md)

## 📝 My Own Notes
> Pick one responsibility above and write a 1-sentence real-world scenario where it matters:
>
> _____________________________________________

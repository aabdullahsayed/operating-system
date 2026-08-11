# Kernel in OS

## 🎯 Learning Goal
Explain what the kernel is, what it controls, and name the main kernel architectures.

---

## 📖 Core Idea
The **kernel** is the core part of the OS — it runs in **privileged mode (kernel mode)** and has full access to hardware. Everything else (apps, and even some OS services) runs in **user mode** with restricted access.

The kernel manages:
- **Process management** (creating, scheduling, terminating processes)
- **Memory management** (allocating/freeing RAM)
- **Device management** (talking to drivers/hardware)
- **File system management**
- **System calls** (the gateway between user mode and kernel mode)

### Kernel Architectures
| Type | Description | Example |
|---|---|---|
| **Monolithic** | Entire OS (drivers, file system, scheduler) runs in kernel space | Linux, older UNIX |
| **Microkernel** | Only bare essentials (IPC, scheduling) in kernel; rest runs in user space | MINIX, QNX |
| **Hybrid** | Mix of both for performance + modularity | Windows NT, macOS (XNU) |

---

## 🧠 Analogy
The kernel is like the **security & operations control room** of a building — it has the master keys (privileged access) and decides who can access what, while regular staff (applications) can only enter rooms they're authorized for.

---

## 🗺️ Mental Map
```
   User Mode:   [App A] [App B] [App C]
                      |   system call   |
   -----------------------------------------
   Kernel Mode: [Process Mgmt][Memory Mgmt][Device Drivers]
                      |
                  Hardware
```

---

## ✅ Active Recall
1. What privilege does kernel mode have that user mode doesn't?
2. Name the three kernel architectures.
3. Why might a microkernel be considered "safer" than a monolithic kernel?

<details>
<summary>🔎 Check your answers</summary>

1. Direct, unrestricted access to hardware and memory.
2. Monolithic, Microkernel, Hybrid.
3. If a driver crashes in a microkernel, it runs in user space and won't crash the whole kernel — in a monolithic kernel, a faulty driver can crash the entire system.
</details>

---

## ✍️ Fill in the Blanks
- The kernel runs in ___________ mode; applications run in ___________ mode.
- A ___________ kernel puts almost everything (drivers, FS) inside kernel space.
- Windows NT and macOS use a ___________ kernel design.

<details>
<summary>Answers</summary>
kernel, user | monolithic | hybrid
</details>

---

## ❓ Quick Self-Quiz
- True/False: Applications can directly modify kernel memory. → **False**, they must go through system calls.
- Which is faster typically, monolithic or microkernel? → **Monolithic** (fewer context switches), though microkernels are more stable/modular.

---

## 🔗 Connects To
- Previous: [Types of OS](02-Types-of-OS.md)
- Next: [System Call](04-System-Call.md) — how user mode talks to the kernel

## 📝 My Own Notes
> Draw (on paper) the boundary between user mode and kernel mode with 2 examples on each side:
>
> _____________________________________________

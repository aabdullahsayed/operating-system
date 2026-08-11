# System Call

## 🎯 Learning Goal
Explain what a system call is, why it's needed, and list common categories.

---

## 📖 Core Idea
A **system call** is the programmatic way a user-mode program requests a service from the kernel — e.g., reading a file, creating a process, or allocating memory. It's the **only legitimate doorway** between user mode and kernel mode.

### Why not let apps access hardware directly?
- **Security**: prevents one app from corrupting another or the OS.
- **Stability**: kernel validates every request.
- **Abstraction**: same system call works regardless of underlying hardware.

### Categories of System Calls
| Category | Purpose | Example |
|---|---|---|
| Process Control | create/terminate/manage processes | `fork()`, `exit()` |
| File Management | open/read/write/close files | `open()`, `read()` |
| Device Management | request/release devices | `ioctl()` |
| Information Maintenance | get/set system data | `getpid()`, `time()` |
| Communication | send data between processes | `pipe()`, `send()` |

---

## 🧠 Analogy
A system call is like **submitting a request form at a government office counter** — you (the app) can't walk into the back office (kernel) yourself; you hand in a form, an authorized clerk (kernel) processes it, and hands back a result.

---

## 🗺️ Flow of a System Call
```
User Process
     |  calls e.g. read()
     v
Library wrapper (e.g. glibc)
     |  triggers trap/interrupt
     v
Switch to Kernel Mode
     |  kernel validates & executes
     v
Return result to User Process (back to user mode)
```

---

## ✅ Active Recall
1. What triggers the switch from user mode to kernel mode during a system call?
2. Name the 5 categories of system calls.
3. Give one example each of a process control call and a file management call.

<details>
<summary>🔎 Check your answers</summary>

1. A trap/software interrupt raised by the system call instruction.
2. Process Control, File Management, Device Management, Information Maintenance, Communication.
3. `fork()` (process control), `open()` (file management).
</details>

---

## ✍️ Fill in the Blanks
- System calls are the interface between ___________ mode and ___________ mode.
- `fork()` belongs to the ___________ category.
- The mechanism that switches CPU privilege level for a system call is called a ___________.

<details>
<summary>Answers</summary>
user, kernel | process control | trap (software interrupt)
</details>

---

## ❓ Quick Self-Quiz
- True/False: `printf()` is itself a system call. → **False**, it's a library function that eventually calls `write()` internally.
- What happens if an invalid system call number is passed? → Kernel returns an error (e.g., `ENOSYS`) instead of crashing.

---

## 🔗 Connects To
- Previous: [Kernel in OS](03-Kernel-in-OS.md)
- Next: [System Initialization](05-System-Initialization.md)

## 📝 My Own Notes
> List 3 system calls you think you use every time you save a file, and guess their names:
>
> _____________________________________________

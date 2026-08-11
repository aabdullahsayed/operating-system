# Introduction to Operating Systems

## 🎯 Learning Goal
By the end of this note, you should be able to explain **what an OS is** and **why we need one**, in your own words, without looking back.

---

## 📖 Core Idea
An **Operating System (OS)** is system software that sits between the **hardware** and the **user/applications**. It manages hardware resources (CPU, memory, disk, I/O devices) and provides a convenient, consistent way for programs to run.

Think of it in two roles:
1. **Resource Manager** — allocates CPU time, memory, and devices among competing programs.
2. **Extended Machine / Abstraction Layer** — hides messy hardware details behind simple interfaces (e.g., you call `open("file.txt")` instead of talking to disk controllers directly).

---

## 🧠 Analogy
Think of an OS like the **manager of an apartment building**:
- Tenants (programs) each want electricity, water, space (CPU, memory, disk).
- The manager (OS) decides who gets what, when, and resolves conflicts — without tenants needing to negotiate with the power company directly.

---

## 🗺️ Mental Map
```
        Applications (Browser, Editor, Games)
                     |
             -----------------
             |  Operating System |
             -----------------
                     |
        Hardware (CPU, RAM, Disk, Devices)
```

---

## ✅ Active Recall — Cover the section above and answer:
1. In one sentence, what does an OS do?
2. Name the **two main roles** of an OS.
3. Why can't applications talk to hardware directly in modern systems?

<details>
<summary>🔎 Check your answers</summary>

1. It manages hardware resources and provides a convenient interface for programs to run.
2. Resource manager + abstraction/extended machine.
3. Direct hardware access would be unsafe (one program could crash/corrupt others) and inconsistent across different hardware — the OS provides a safe, uniform interface.
</details>

---

## ✍️ Fill in the Blanks
- The OS acts as an interface between _______ and _______.
- The OS hides hardware complexity through ___________.
- Without an OS, every application would need to manage ___________ directly.

<details>
<summary>Answers</summary>
hardware, user/applications | abstraction | hardware resources
</details>

---

## ❓ Quick Self-Quiz (Yes/No + Why)
- Is a compiler part of the OS? → **No**, it's application software that runs on top of the OS.
- Does the OS run only one program at a time on modern systems? → **No**, it multitasks by sharing CPU time.

---

## 🔗 Connects To
- Next: [Types of OS](02-Types-of-OS.md)
- Later: [System Call](04-System-Call.md) (how programs actually ask the OS for services)

## 📝 My Own Notes
> Write your own explanation here, in your own words, before moving on:
>
> _____________________________________________

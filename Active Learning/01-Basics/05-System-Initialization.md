# System Initialization (Boot Process)

## 🎯 Learning Goal
Be able to list the boot sequence steps in order and explain what each does.

---

## 📖 Core Idea
System initialization (**booting**) is the sequence of steps a computer takes from power-on to a usable OS.

### The Boot Sequence
1. **Power On** → CPU starts executing at a fixed memory address.
2. **BIOS/UEFI** → firmware runs POST (Power-On Self-Test), checks hardware.
3. **Bootloader** (e.g., GRUB) → located via MBR/GPT, loads the OS kernel into memory.
4. **Kernel Initialization** → kernel sets up memory management, device drivers, schedules the first process.
5. **Init Process** (`init`/`systemd`) → the first user-space process (PID 1); starts system services.
6. **User Login / Shell / GUI** → system is ready for the user.

---

## 🧠 Analogy
Booting is like **starting a car**:
- POST = checking engine, fuel, brakes before ignition.
- Bootloader = the ignition switch that gets the engine running.
- Kernel init = engine control unit taking over.
- Init process = putting the car into "drive," ready to be used.

---

## 🗺️ Mental Map
```
Power On → BIOS/UEFI (POST) → Bootloader → Kernel Init → init/systemd → Login/GUI
```

---

## ✅ Active Recall
1. What is POST, and when does it happen?
2. What is the role of the bootloader?
3. What is PID 1, and why is it special?

<details>
<summary>🔎 Check your answers</summary>

1. Power-On Self-Test — happens right after power on, checked by BIOS/UEFI to verify hardware works.
2. It locates and loads the OS kernel into memory and hands control to it.
3. PID 1 is the first user-space process (init/systemd) — it's the ancestor of all other processes and restarts critical services if they die.
</details>

---

## ✍️ Order the Steps
Put these in correct boot order: `[Kernel Init]`, `[BIOS/UEFI POST]`, `[Login/GUI]`, `[Bootloader]`, `[init/systemd]`, `[Power On]`

<details>
<summary>Answer</summary>
Power On → BIOS/UEFI POST → Bootloader → Kernel Init → init/systemd → Login/GUI
</details>

---

## ❓ Quick Self-Quiz
- True/False: The kernel is loaded directly by BIOS without a bootloader. → **False**, BIOS/UEFI hands off to a bootloader which loads the kernel.
- What's the modern replacement for legacy `init` on many Linux distros? → **systemd**.

---

## 🔗 Connects To
- Previous: [System Call](04-System-Call.md)
- Next section: [Process Introduction](../02-Process-Scheduling/01-Process-Introduction.md)

## 📝 My Own Notes
> Time your own computer's boot — which stage do you think takes longest, and why?
>
> _____________________________________________

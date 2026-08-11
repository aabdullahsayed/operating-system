# Types of Operating Systems

## 🎯 Learning Goal
Be able to name each major OS type, give one defining trait, and one real example.

---

## 📖 Core Idea
| Type | Defining Trait | Example |
|---|---|---|
| **Batch OS** | Jobs grouped in batches, no user interaction during execution | Early mainframes |
| **Time-Sharing OS** | CPU time divided into slices among multiple users/programs | UNIX |
| **Distributed OS** | Manages a group of independent computers as one system | Google's internal systems |
| **Network OS** | Provides services to computers connected on a network | Windows Server |
| **Real-Time OS (RTOS)** | Guarantees response within a strict time limit | Pacemakers, flight control |
| **Mobile OS** | Optimized for touch, battery, limited resources | Android, iOS |

---

## 🧠 Analogy
- **Batch** = dropping off a stack of forms at an office and coming back tomorrow.
- **Time-Sharing** = a barber who gives every customer a few minutes, rotating quickly so everyone *feels* attended to.
- **Real-Time** = an airbag system — being "a bit late" is a failure, not just an inconvenience.

---

## ✅ Active Recall — Cover the table and answer:
1. Which OS type is used when a missed deadline could be dangerous?
2. What's the key difference between Batch and Time-Sharing OS?
3. Give one example of a Distributed OS use case.

<details>
<summary>🔎 Check your answers</summary>

1. Real-Time OS (RTOS).
2. Batch runs jobs with no user interaction until done; Time-Sharing lets multiple users interact with the system "simultaneously" via CPU slicing.
3. Large-scale systems like Google search infrastructure, distributed file systems.
</details>

---

## ✍️ Match the Type to the Scenario
Match each scenario to a type (Batch / Time-Sharing / RTOS / Mobile / Distributed):
- a) A hospital heart-rate monitor → ______
- b) A university server where 50 students code at once → ______
- c) Payroll processing run overnight → ______
- d) Your smartphone → ______
- e) A cluster running a global search engine → ______

<details>
<summary>Answers</summary>
a) RTOS b) Time-Sharing c) Batch d) Mobile e) Distributed
</details>

---

## ❓ Quick Self-Quiz
- True/False: A Real-Time OS prioritizes throughput over deadlines. → **False** (it prioritizes meeting deadlines, even at the cost of throughput).
- True/False: Time-sharing systems give the illusion of simultaneous execution. → **True**.

---

## 🔗 Connects To
- Previous: [Introduction](01-Introduction.md)
- Next: [Kernel in OS](03-Kernel-in-OS.md)

## 📝 My Own Notes
> Pick one OS type and describe a real device/system you use that runs it:
>
> _____________________________________________

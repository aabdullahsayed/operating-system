# 📘 Operating System Topics

## 🔹 Basics
- [Introduction](01-Basics/01-Introduction.md)
- [Types of OS](01-Basics/02-Types-of-OS.md)
- [Kernel in OS](01-Basics/03-Kernel-in-OS.md)
- [System Call](01-Basics/04-System-Call.md)
- [System Initialization](01-Basics/05-System-Initialization.md)
- [Process Scheduling](01-Basics/06-Process-Scheduling.md)

---

## 🔹 Process Management
- [Process Introduction](02-Process-Management/01-Process-Introduction.md)
- [Process Control Block](02-Process-Management/02-Process-Control-Block.md)
- [Process Table](02-Process-Management/03-Process-Table.md)
- [Process Management Introduction](02-Process-Management/04-Process-Management-Introduction.md)
- [Process States](02-Process-Management/05-Process-States.md)
- [Process Scheduler](02-Process-Management/06-Process-Scheduler.md)
- [CPU Scheduling Algorithms](02-Process-Management/07-CPU-Scheduling-Algorithms.md)
- [Preemptive vs Non-Preemptive](02-Process-Management/08-Preemptive-vs-Non-Preemptive.md)
- [Dispatcher vs Scheduler](02-Process-Management/09-Dispatcher-vs-Scheduler.md)
- [Starvation and Aging](02-Process-Management/10-Starvation-and-Aging.md)

---

## 🔹 Process Synchronization
- [Inter Process Communication](03-Process-Synchronization/01-Inter-Process-Communication.md)
- [Process Synchronization](03-Process-Synchronization/02-Process-Synchronization.md)
- [Race Condition](03-Process-Synchronization/03-Race-Condition.md)
- [Critical Section](03-Process-Synchronization/04-Critical-Section.md)
- [Solutions to Process Synchronization Problems](03-Process-Synchronization/05-Solutions-to-Process-Synchronization-Problems.md)
- [Peterson's Algorithm](03-Process-Synchronization/06-Petersons-Algorithm.md)
- [Dekker's Algorithm](03-Process-Synchronization/07-Dekkers-Algorithm.md)
- [Bakery Algorithm](03-Process-Synchronization/08-Bakery-Algorithm.md)
- [Hardware Based Solutions](03-Process-Synchronization/09-Hardware-Based-Solutions.md)
- [Semaphores](03-Process-Synchronization/10-Semaphores.md)
- [Mutex vs Semaphore](03-Process-Synchronization/11-Mutex-vs-Semaphore.md)
- [Monitors](03-Process-Synchronization/12-Monitors.md)
- [Priority Inversion](03-Process-Synchronization/13-Priority-Inversion.md)
- [Classical IPC Problems](03-Process-Synchronization/14-Classical-IPC-Problems.md)

---

## 🔹 Deadlock
- [Introduction](04-Deadlock/01-Introduction.md)
- [Deadlock Handling](04-Deadlock/02-Deadlock-Handling.md)
- [Deadlock Prevention](04-Deadlock/03-Deadlock-Prevention.md)
- [Banker's Algorithm for Deadlock Avoidance](04-Deadlock/04-Bankers-Algorithm-for-Deadlock-Avoidance.md)
- [Detection and Recovery](04-Deadlock/05-Detection-and-Recovery.md)
- [Starvation and Livelock](04-Deadlock/06-Starvation-and-Livelock.md)
- [Resource Allocation Graph (RAG)](04-Deadlock/07-Resource-Allocation-Graph-(RAG).md)
- [Methods of Resource Allocation](04-Deadlock/08-Methods-of-Resource-Allocation.md)
- [Program for Deadlock Free Condition](04-Deadlock/09-Program-for-Deadlock-Free-Condition.md)

---

## 🔹 Multithreading
- [Operating System Thread](05-Multithreading/01-Operating-System-Thread.md)
- [User Level vs Kernel Level Threads](05-Multithreading/02-User-Level-vs-Kernel-Level-Threads.md)
- [Process-based and Thread-based Multitasking](05-Multithreading/03-Process-based-and-Thread-based-Multitasking.md)
- [Multithreading Models](05-Multithreading/04-Multithreading-Models.md)
- [Benefits of Multithreading](05-Multithreading/05-Benefits-of-Multithreading.md)

---

# 🔹 Memory Management

### 1. Basics
- [Introduction to Memory and Memory Units](06-Memory-Management/01-Basics/01-Introduction-to-Memory-and-Memory-Units.md)
- [Memory Management in Operating System](06-Memory-Management/01-Basics/02-Memory-Management-in-Operating-System.md)
- [Logical and Physical Address in Operating System](06-Memory-Management/01-Basics/03-Logical-and-Physical-Address-in-Operating-System.md)

### 2. Contiguous Allocation
- [Implementation of Contiguous Memory Management](06-Memory-Management/02-Contiguous-Allocation/01-Implementation-of-Contiguous-Memory-Management.md)
- [Internal Fragmentation](06-Memory-Management/02-Contiguous-Allocation/02-Internal-Fragmentation.md)
- [External Fragmentation](06-Memory-Management/02-Contiguous-Allocation/03-External-Fragmentation.md)
- [Program for Next Fit Algorithm](06-Memory-Management/02-Contiguous-Allocation/04-Program-for-Next-Fit-Algorithm.md)
- [Buddy System: Memory Allocation Technique](06-Memory-Management/02-Contiguous-Allocation/05-Buddy-System-Memory-Allocation-Technique.md)

### 3. Non-Contiguous Allocation
- [Non-Contiguous Allocation in Operating System](06-Memory-Management/03-Non-Contiguous-Allocation/01-Non-Contiguous-Allocation-in-Operating-System.md)
- [Paging](06-Memory-Management/03-Non-Contiguous-Allocation/02-Paging.md)
- [Page Table Entries](06-Memory-Management/03-Non-Contiguous-Allocation/03-Page-Table-Entries.md)
- [Segmentation](06-Memory-Management/03-Non-Contiguous-Allocation/04-Segmentation.md)
- [Segmentation with Paging](06-Memory-Management/03-Non-Contiguous-Allocation/05-Segmentation-with-Paging.md)

### 4. Advanced Memory Concepts
- [Overlays in Memory Management](06-Memory-Management/04-Advanced-Memory-Concepts/01-Overlays-in-Memory-Management.md)
- [Virtual Memory](06-Memory-Management/04-Advanced-Memory-Concepts/02-Virtual-Memory.md)
- [Demand Paging](06-Memory-Management/04-Advanced-Memory-Concepts/03-Demand-Paging.md)
- [Page Fault Handling](06-Memory-Management/04-Advanced-Memory-Concepts/04-Page-Fault-Handling.md)
- [Swap Space](06-Memory-Management/04-Advanced-Memory-Concepts/05-Swap-Space.md)

### 5. Page Replacement & Thrashing
- [Page Replacement Algorithms](06-Memory-Management/05-Page-Replacement-Thrashing/01-Page-Replacement-Algorithms.md)
- [Belady's Anomaly](06-Memory-Management/05-Page-Replacement-Thrashing/02-Beladys-Anomaly.md)
- [Second Chance (Clock) Policy](06-Memory-Management/05-Page-Replacement-Thrashing/03-Second-Chance-Clock-Policy.md)
- [Techniques to Handle Thrashing](06-Memory-Management/05-Page-Replacement-Thrashing/04-Techniques-to-Handle-Thrashing.md)
- [Working Set in Paging](06-Memory-Management/05-Page-Replacement-Thrashing/05-Working-Set-in-Paging.md)

### 6. Kernel & System-Level Concepts
- [Allocating Kernel Memory (Buddy System & Slab System)](06-Memory-Management/06-Kernel-System-Level-Concepts/01-Allocating-Kernel-Memory-(Buddy-System-and-Slab-System).md)
- [Memory Interleaving](06-Memory-Management/06-Kernel-System-Level-Concepts/02-Memory-Interleaving.md)
- [OS-based Virtualization](06-Memory-Management/06-Kernel-System-Level-Concepts/03-OS-based-Virtualization.md)

---

## 🔹 Disk Management
- [File Systems](07-Disk-Management/01-File-Systems.md)
- [Unix File System](07-Disk-Management/02-Unix-File-System.md)
- [File Directory Path Name](07-Disk-Management/03-File-Directory-Path-Name.md)
- [Structures of Directory](07-Disk-Management/04-Structures-of-Directory.md)
- [File Allocation Methods](07-Disk-Management/05-File-Allocation-Methods.md)
- [File Access Methods](07-Disk-Management/06-File-Access-Methods.md)
- [Secondary Memory](07-Disk-Management/07-Secondary-Memory.md)
- [Hard Disk Drive](07-Disk-Management/08-Hard-Disk-Drive.md)
- [Disk Scheduling Algorithms](07-Disk-Management/09-Disk-Scheduling-Algorithms.md)
- [Program for SSTF Disk Scheduling Algorithm](07-Disk-Management/10-Program-for-SSTF-Disk-Scheduling-Algorithm.md)
- [Spooling](07-Disk-Management/11-Spooling.md)
- [Spooling vs Buffering](07-Disk-Management/12-Spooling-vs-Buffering.md)
- [Free Space Management](07-Disk-Management/13-Free-Space-Management.md)
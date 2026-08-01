
# System Call

| **Topic**         | **Explanation**                                                                                                                                                                                                                               |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Theory**        | A **System Call** is the controlled interface that allows a user program to request services from the operating system (kernel). User programs cannot directly access hardware, so they must use system calls.                                |
| **Easy Scenario** | Imagine you're in a **bank**. Customers (**user programs**) cannot enter the vault (**hardware**) directly. They ask the **bank teller** (**system call**), who communicates with the manager (**kernel**) and returns the requested service. |
| **Real Example**  | When you save a file in Microsoft Word, Word doesn't write to the SSD directly. It uses a system call, and the kernel performs the disk operation.                                                                                            |

---

# Why Do We Need System Calls?

| **Reason**          | **Easy Scenario**                                      | **Real Example**                                           |
| ------------------- | ------------------------------------------------------ | ---------------------------------------------------------- |
| Hardware protection | Students cannot enter the principal's office directly. | Applications cannot directly access RAM or disks.          |
| Security            | Only authorized employees enter a server room.         | The kernel checks permissions before accessing files.      |
| Standard interface  | Everyone fills out the same application form.          | Every application uses the same OS API to access hardware. |

---

# How a System Call Works

| **Step** | **What Happens?**                                   | **Easy Scenario**                                         |
| -------- | --------------------------------------------------- | --------------------------------------------------------- |
| **1**    | User program needs an OS service.                   | A customer wants to withdraw money.                       |
| **2**    | Program executes a system call.                     | The customer talks to the bank teller.                    |
| **3**    | CPU switches from **User Mode** to **Kernel Mode**. | The teller enters the secure vault area.                  |
| **4**    | Kernel performs the requested task.                 | The manager approves and processes the withdrawal.        |
| **5**    | Kernel returns the result.                          | The teller gives the customer the money.                  |
| **6**    | CPU switches back to **User Mode**.                 | The customer leaves the counter and continues their work. |

---

# Types of System Calls

| **Type**                             | **Purpose**                                           | **Easy Scenario**                             | **Real Example**                                 |
| ------------------------------------ | ----------------------------------------------------- | --------------------------------------------- | ------------------------------------------------ |
| **File System**                      | Create, open, read, write, and delete files.          | Borrowing or returning a book from a library. | Opening `report.pdf`, saving a document.         |
| **Process Control**                  | Create, execute, synchronize, or terminate processes. | A manager hires or dismisses employees.       | Running Chrome, creating a new process.          |
| **Memory Management**                | Allocate and free memory.                             | Assigning seats to students in a classroom.   | Giving RAM to an application.                    |
| **Interprocess Communication (IPC)** | Allows processes to exchange data.                    | Two departments communicate through email.    | Chrome communicating with a background service.  |
| **Device Management**                | Access hardware devices like printers and disks.      | Booking a shared printer in an office.        | Printing a document or reading from a USB drive. |

---

# Common Examples of System Calls

| **User Action**     | **System Call Used** |
| ------------------- | -------------------- |
| Open a file         | `open()`             |
| Read a file         | `read()`             |
| Write to a file     | `write()`            |
| Close a file        | `close()`            |
| Create a process    | `fork()`             |
| Run another program | `exec()`             |

---

# Scenario-Based Interview Questions

| **Scenario**                                                                        | **Expected Answer**                                                                                                                                                        | **Reason**                                                      |
| ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Why can't a user program access the hard disk directly?                             | Because it must use **system calls**.                                                                                                                                      | The kernel controls hardware access for security and stability. |
| What happens when you click **Save** in Microsoft Word?                             | Word makes a **file system system call**, and the kernel writes the data to disk.                                                                                          | Applications cannot access storage directly.                    |
| A program needs to print a document. Which type of system call is used?             | **Device Management**                                                                                                                                                      | Printing requires communication with the printer.               |
| A program creates a child process. Which type of system call is involved?           | **Process Control**                                                                                                                                                        | Process creation is part of process management.                 |
| An application requests more RAM while running. Which system call category is used? | **Memory Management**                                                                                                                                                      | The kernel allocates additional memory.                         |
| Two applications need to exchange data. Which system call category is appropriate?  | **Interprocess Communication (IPC)**                                                                                                                                       | IPC provides communication mechanisms between processes.        |
| Does every system call cause a context switch?                                      | **No.** It always causes a **mode switch** (User Mode → Kernel Mode). A **context switch** occurs only if the process is blocked or the scheduler chooses another process. |                                                                 |
| What is the difference between a system call and a normal function call?            | A **function call** executes within the application's process, while a **system call** transfers control to the **kernel** to request an operating system service.         |                                                                 |

---



## Overview

## Key Concepts

## Explanation

## Example

## Advantages

## Disadvantages

## Interview Questions

## Summary

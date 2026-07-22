# 1.1 — Introduction to Linux

## What is Linux?

Linux is a family of open-source operating system **kernels** first
released by Linus Torvalds in 1991. What people usually call "Linux" is
actually a **distribution** (distro): the kernel plus a collection of
software (shell, package manager, desktop environment, utilities).

Common distros you'll encounter:

| Distro | Package manager | Common use |
|---|---|---|
| Ubuntu / Debian | `apt` | Servers, desktops, beginners |
| Fedora / RHEL / CentOS | `dnf` / `yum` | Enterprise servers |
| Arch Linux | `pacman` | Advanced users, rolling release |
| Alpine | `apk` | Tiny containers |

This guide uses **Ubuntu/Debian syntax** (`apt`) for package examples,
but 95% of what you learn transfers directly to any distro — only the
package manager commands differ.

## Why learn the command line?

- It's faster than clicking through menus once you know it
- It's scriptable — automate anything you do more than once
- It works identically over SSH on a remote server with no GUI
- Every serious backend, DevOps, or sysadmin job assumes you know it

## The shell

The **shell** is the program that reads commands you type and executes
them. The most common shell is **Bash** (Bourne Again SHell). When you
open a terminal, you're talking to Bash.

Try it:

```bash
$ echo "Hello, Linux!"
→ Hello, Linux!
```

`echo` just prints text back to you — the simplest possible command.

## Anatomy of a command

```
command [options] [arguments]
```

Example:

```bash
$ ls -l /home
```

- `ls` — the command (list directory contents)
- `-l` — an option/flag (long format)
- `/home` — the argument (what to list)

## Getting help

Three ways to learn what a command does, without leaving the terminal:

```bash
$ man ls        # full manual page, press 'q' to quit
$ ls --help     # quick summary of options
$ whatis ls     # one-line description
```

## Try It Yourself

- [ ] Run `echo "I am learning Linux"`
- [ ] Run `whoami`, `hostname`, and `date`
- [ ] Run `man ls`, scroll a bit with the arrow keys, then quit with `q`
- [ ] Run `ls --help` and find the flag that shows hidden files

<details>
<summary>Hint for the last one</summary>
Look for `-a, --all` in the output.
</details>

## Quiz

**Q1. What's the difference between the Linux kernel and a distro?**

<details>
<summary>Show answer</summary>
The kernel is the core program that talks to hardware and manages
processes/memory. A distro is the kernel bundled with a package manager,
utilities, and often a desktop environment — e.g. Ubuntu, Fedora, Arch.
</details>

**Q2. How do you quit the `man` page viewer?**

<details>
<summary>Show answer</summary>
Press `q`.
</details>

**Q3. In `ls -la /var/log`, which part is the option and which is the argument?**

<details>
<summary>Show answer</summary>
`-la` is the option (combining `-l` and `-a`), `/var/log` is the
argument (the directory being listed).
</details>

---
Next: `02-filesystem-navigation.md`

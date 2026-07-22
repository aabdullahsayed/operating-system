# 2.4 — Users and Groups

## Why this matters

Linux is multi-user by design. Every process runs as some user; every
file is owned by some user and group. Understanding this model is
essential before you touch a real server.

## Key files

```bash
$ cat /etc/passwd     # user accounts: name:x:UID:GID:comment:home:shell
$ cat /etc/shadow      # hashed passwords (root-only readable)
$ cat /etc/group        # group definitions
```

Example `/etc/passwd` line:
```
alice:x:1001:1001:Alice Smith:/home/alice:/bin/bash
```
Fields: username, password placeholder (`x` = stored in `/etc/shadow`),
UID, GID, comment/full name, home dir, default shell.

## Managing users

```bash
$ sudo useradd -m -s /bin/bash alice     # create user with home dir + shell
$ sudo passwd alice                        # set/change alice's password
$ sudo usermod -aG sudo alice                # add alice to the "sudo" group
$ sudo userdel -r alice                        # delete user AND their home dir
$ id alice                                       # show alice's UID, GID, groups
```

> Always use `-aG` (append to group) with `usermod`, never plain `-G` —
> without `-a`, you REPLACE all of the user's existing groups.

## Managing groups

```bash
$ sudo groupadd developers          # create a group
$ sudo usermod -aG developers alice   # add alice to it
$ groups alice                         # list alice's groups
$ sudo gpasswd -d alice developers       # remove alice from a group
```

## `sudo` — running commands as another user (usually root)

```bash
$ sudo apt update           # run one command as root
$ sudo -i                     # get an interactive root shell
$ sudo -u alice whoami          # run a command as a specific user
$ sudo visudo                    # SAFELY edit /etc/sudoers (syntax-checked)
```

`visudo` is the only safe way to edit sudo permissions — it validates
syntax before saving, preventing you from locking yourself out.

## Switching users

```bash
$ su alice          # switch to alice, needs alice's password
$ su -                 # switch to root, loads root's full environment
```

`su` vs `sudo`: `su` requires the *target* user's password; `sudo`
requires *your own* password and only works if you're granted
permission in `/etc/sudoers`.

## Try It Yourself

(Run these in a disposable container/VM, not your main machine!)

- [ ] Create a new user called `testuser` with a home directory
- [ ] Set a password for `testuser`
- [ ] Create a group called `testgroup` and add `testuser` to it
- [ ] Run `id testuser` to confirm group membership
- [ ] Switch to `testuser` with `su - testuser`, then `exit` back
- [ ] Delete `testuser` and their home directory

<details>
<summary>Full solution</summary>

```bash
$ sudo useradd -m -s /bin/bash testuser
$ sudo passwd testuser
$ sudo groupadd testgroup
$ sudo usermod -aG testgroup testuser
$ id testuser
$ su - testuser
$ exit
$ sudo userdel -r testuser
```
</details>

## Quiz

**Q1. Why is `usermod -aG` safer than `usermod -G`?**

<details>
<summary>Show answer</summary>
`-G` alone replaces the user's entire group list with the one specified,
potentially removing them from groups they should stay in. `-aG` appends
the new group while preserving existing memberships.
</details>

**Q2. What's the practical difference between `su` and `sudo`?**

<details>
<summary>Show answer</summary>
`su` switches to another user's identity and requires *that user's*
password. `sudo` runs a single command as another user (typically root)
using *your own* password, provided you're authorized in
`/etc/sudoers` — no need to know root's password at all.
</details>

**Q3. Why should you always edit sudo permissions with `visudo` instead of a normal text editor?**

<details>
<summary>Show answer</summary>
`visudo` validates the syntax of `/etc/sudoers` before saving. A normal
editor could save a broken file and lock every user, including you, out
of `sudo` access entirely.
</details>

---
Next: `05-networking-basics.md`

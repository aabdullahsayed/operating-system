# 06 · Citizens Office 🪪 (User Management)

## 🎬 Story
Serverville has citizens. Each has an ID card (**UID**), belongs to clubs (**groups**), and has rules for which doors they may open. When a new colleague, Riya, joins, Nova must create her account, put her in the right clubs, and hand her only the keys she needs. This is the **principle of least privilege**.

---

## 📖 Concepts

### 1. Where users live
```
/etc/passwd   username:x:UID:GID:comment:home:shell
/etc/shadow   password hashes (root-only)
/etc/group    group name : GID : members
```
- UID 0 = root. System accounts usually < 1000. Humans usually ≥ 1000.
- Check yourself: `id`, `whoami`, `groups`.

### 2. Create / delete / update users
```bash
sudo useradd -m -s /bin/bash riya      # -m make home, -s shell
sudo passwd riya                        # set password
sudo usermod -aG sudo riya              # ADD to group (-a is crucial!)
sudo usermod -s /bin/zsh riya           # change shell
sudo usermod -L riya                    # lock account
sudo userdel riya                       # delete user
sudo userdel -r riya                    # delete + home folder
```
(Debian/Ubuntu also have friendlier `adduser` / `deluser`.)

> ⚠️ `usermod -G group user` **without `-a`** replaces all their groups. Always write `-aG`.

### 3. Users and groups
```bash
sudo groupadd devs
sudo usermod -aG devs riya
getent group devs                       # who is in it
sudo gpasswd -d riya devs               # remove from group
```
A user has one **primary group** (new files get it) and many **secondary groups**.
Group membership applies on **next login** (or `newgrp devs`).

### 4. Managing permissions (users + files together)
Permissions have three audiences: user, group, others (chapter 02).
```bash
sudo mkdir /srv/project
sudo chown root:devs /srv/project
sudo chmod 2775 /srv/project            # setgid (2): new files inherit group 'devs'
```
- **sudo:** edit rules with `sudo visudo` (checks syntax so you can't lock yourself out).
- Give a group admin rights: a line like `%devs ALL=(ALL) ALL` in sudoers (or add to the `sudo`/`wheel` group).
- Special bits: `setuid` (4) run as file owner, `setgid` (2), `sticky` (1, like `/tmp`: only owner can delete own files).

---

## 🛠 Hands-on lab

```bash
sudo useradd -m -s /bin/bash riya
sudo passwd riya                 # choose any password for the lab
id riya
sudo groupadd devs
sudo usermod -aG devs riya
id riya                          # devs now listed
sudo mkdir /srv/project
sudo chown nova:devs /srv/project          # replace nova with your username
sudo chmod 2770 /srv/project               # owner+group only, setgid
ls -ld /srv/project                        # drwxrws---

# become riya for a moment
sudo -u riya bash -c 'cd /srv/project && touch riya.txt && ls -l'
sudo -u nobody ls /srv/project             # Permission denied (not in devs)

# cleanup
sudo userdel -r riya
sudo groupdel devs
sudo rmdir /srv/project
```
👉 **Observe:** why did `riya.txt` get group `devs` automatically? (setgid directory.)

---

## 🧠 Cheat-sheet
| Task | Command |
|------|---------|
| Who am I / my groups | `id` |
| New user with home | `useradd -m -s /bin/bash u` |
| Add to group | `usermod -aG g u` |
| Lock / delete | `usermod -L` / `userdel -r` |
| Safe sudo edit | `visudo` |
| Files of a group | `chown :g f` + `chmod g+rw f` |

## 🎯 Challenge
Create users `alice` and `bob`, a group `team`, a shared folder only `team` can read/write, and prove `alice` can write while a non-member cannot. Clean everything up at the end.

# 08 · The Market 🛒 (Package Management)

## 🎬 Story
In Serverville you don't bake every loaf from wheat. You go to **The Market**, where trusted stalls (**repositories**) sell ready-made goods (**packages**). A **package manager** is your shopping assistant: it finds items, checks they're genuine (signatures), carries their **dependencies**, and can return them cleanly.

---

## 📖 Concepts

### 1. Package repositories
A repository is a server with signed packages and an index. Your system keeps a local copy of the index; **refresh it before installing** or you shop from an old catalogue.
- Debian/Ubuntu: `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`
- Fedora/RHEL: `/etc/yum.repos.d/`

### 2. The families
| Family | Low-level | High-level tool | Package |
|--------|-----------|-----------------|---------|
| Debian, Ubuntu, Mint | `dpkg` | `apt` | `.deb` |
| Fedora, RHEL, Rocky | `rpm` | `dnf` | `.rpm` |
| Arch | | `pacman` | `.pkg.tar.zst` |
| openSUSE | `rpm` | `zypper` | `.rpm` |
| Alpine | | `apk` | `.apk` |

### 3. Everyday actions (Debian/Ubuntu | Fedora | Arch)
| Action | apt | dnf | pacman |
|--------|-----|-----|--------|
| Refresh index | `sudo apt update` | (automatic) | `sudo pacman -Sy` |
| Search | `apt search x` | `dnf search x` | `pacman -Ss x` |
| Info | `apt show x` | `dnf info x` | `pacman -Si x` |
| Install | `sudo apt install x` | `sudo dnf install x` | `sudo pacman -S x` |
| Remove | `sudo apt remove x` | `sudo dnf remove x` | `sudo pacman -R x` |
| Upgrade all | `sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` |
| List installed | `apt list --installed` | `dnf list installed` | `pacman -Q` |
| Which package owns file | `dpkg -S /path` | `rpm -qf /path` | `pacman -Qo /path` |

Extras on apt:
- `sudo apt purge x` removes config files too.
- `sudo apt autoremove` removes dependencies nobody needs now.
- `dpkg -L x` lists files a package installed.

> On Arch, don't do a partial `-Sy` then install; always full `-Syu`.

### 4. Snap (and friends)
**Snap** packages bundle an app with its libraries, sandboxed, auto-updating, same everywhere. Alternatives: **Flatpak**, **AppImage**.
```bash
snap find htop
sudo snap install htop
snap list
sudo snap refresh
sudo snap remove htop
```
Trade-off: bigger and a bit slower to start, but newer versions and fewer dependency headaches.

---

## 🛠 Hands-on lab (Debian/Ubuntu; translate with the table above)

```bash
sudo apt update
apt search tree | head
apt show tree
sudo apt install -y tree cowsay
cowsay "Welcome to The Market"
apt list --installed 2>/dev/null | grep -E "^(tree|cowsay)"
which tree && dpkg -S "$(which tree)"       # who owns this file?
dpkg -L cowsay | head
sudo apt remove -y cowsay
sudo apt autoremove -y
sudo apt purge -y tree
```
Look at your repos:
```bash
cat /etc/apt/sources.list 2>/dev/null; ls /etc/apt/sources.list.d/
```
Try Snap (install it first if missing: `sudo apt install snapd`):
```bash
snap list ; snap info hello-world
```

---

## 🧠 Cheat-sheet
```
update index → install → verify → remove → autoremove
"which package owns this file?"  dpkg -S / rpm -qf
Never: download random .deb/.sh from unknown sites and run as root.
```

## 🎯 Challenge
Install `htop`, find which package provides `/usr/bin/htop`, list its files, remove it with its config, then clean unused dependencies.

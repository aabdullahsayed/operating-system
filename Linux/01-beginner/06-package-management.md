# 1.6 — Package Management

## Why package managers exist

Instead of downloading software from random websites, Linux distros use
package managers that fetch trusted, versioned software (and their
dependencies) from central repositories.

## Debian/Ubuntu: `apt`

```bash
$ sudo apt update                 # refresh the list of available packages
$ sudo apt upgrade                 # upgrade all installed packages
$ sudo apt install htop             # install a package
$ sudo apt remove htop              # remove a package (keep config files)
$ sudo apt purge htop                # remove a package AND its config files
$ apt search "text editor"           # search for packages
$ apt show htop                       # show details about a package
$ apt list --installed                 # list everything installed
```

> Always run `sudo apt update` before `install` or `upgrade` — it
> refreshes the package index so you're not installing stale versions.

## Fedora/RHEL: `dnf`

```bash
$ sudo dnf install htop
$ sudo dnf remove htop
$ sudo dnf update
$ dnf search htop
```

## Arch: `pacman`

```bash
$ sudo pacman -Syu          # sync + full system upgrade
$ sudo pacman -S htop        # install
$ sudo pacman -R htop         # remove
```

## Universal / cross-distro formats

These work regardless of distro, useful for apps not in your default repo:

```bash
$ sudo snap install code --classic     # Snap (Canonical)
$ flatpak install flathub org.gimp.GIMP # Flatpak
```

## Installing from source (last resort)

When something isn't packaged at all:

```bash
$ ./configure
$ make
$ sudo make install
```

This compiles from source — slower, and you're responsible for updates.
Prefer your package manager whenever possible.

## Try It Yourself

- [ ] Run `sudo apt update` (or your distro's equivalent)
- [ ] Install `htop` and run it (press `q` to quit)
- [ ] Run `apt show htop` and read the description
- [ ] Remove `htop` again with `sudo apt remove htop`
- [ ] Search for a package related to "curl" with `apt search curl`

<details>
<summary>No sudo access / on Docker?</summary>

Inside a fresh `ubuntu` Docker container you're already root, so drop
`sudo` entirely:
```bash
$ apt update && apt install -y htop
```
</details>

## Quiz

**Q1. What's the difference between `apt remove` and `apt purge`?**

<details>
<summary>Show answer</summary>
`remove` uninstalls the package's binaries but keeps its configuration
files behind. `purge` removes the binaries *and* the configuration files
completely.
</details>

**Q2. Why should you run `apt update` before `apt install`?**

<details>
<summary>Show answer</summary>
`apt update` refreshes the local index of what packages/versions are
available from your repositories. Without it, `apt install` may try to
fetch an outdated or nonexistent package version.
</details>

**Q3. Name one advantage of Flatpak/Snap over your distro's native package manager.**

<details>
<summary>Show answer</summary>
They're cross-distro — the same package works identically on Ubuntu,
Fedora, Arch, etc. — and they sandbox the application, which is good for
security and for apps not available in your distro's default repos.
</details>

---
🎉 **Beginner stage complete!** Head to `04-exercises-and-quizzes/01-beginner-lab.md`
for a mixed practice lab before moving on to `02-intermediate/`.

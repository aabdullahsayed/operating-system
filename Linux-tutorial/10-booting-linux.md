# 10 · The Gates 🚪 (Booting Linux)

## 🎬 Story
Every morning Serverville wakes from a deep sleep. A **tiny sleepy guard** (firmware) checks the lights, hands a key to the **gatekeeper** (boot loader), who wakes the **city's brain** (kernel). The brain opens a temporary tool shed (initramfs), finds the real city, and finally wakes the **chief engineer** (systemd). Then the doors open for citizens (login).

When the city fails to wake up, Nova follows these gates one by one.

---

## 📖 Concepts

### 1. The boot chain
```
Power → Firmware (BIOS/UEFI) → Boot loader (GRUB) → Kernel + initramfs → systemd (PID 1) → services → login
```
1. **Firmware.** Checks hardware (POST), finds a boot device. **UEFI** reads a small FAT partition (the **ESP**). Old **BIOS** reads the first sector (MBR).
2. **Boot loader.** **GRUB2** (or systemd-boot) shows the menu, loads the kernel + initramfs, passes **kernel parameters**.
3. **Kernel.** Sets up memory, CPUs, drivers; mounts the **initramfs** (a tiny temporary root) that has the drivers needed to find the real root disk (RAID, LVM, encryption).
4. **systemd.** Switches to the real root, starts units until it reaches the default **target** (`multi-user` = text, `graphical` = desktop).

### 2. Boot loaders
- Config: `/boot/grub/grub.cfg` (generated! don't hand-edit). Edit `/etc/default/grub` then run `sudo update-grub` (Debian) or `sudo grub2-mkconfig -o /boot/grub2/grub.cfg` (RHEL).
- At the menu press **`e`** to edit a boot entry once (add `single` or `systemd.unit=rescue.target` for rescue mode).
- Dual boot, kernel choice, recovery entries all live here.

### 3. Logs: the black box recorder
```bash
journalctl -b              # this boot
journalctl -b -1           # previous boot (needs persistent journal)
journalctl -b -p err       # errors only
dmesg -T | less            # kernel ring buffer (hardware, drivers)
dmesg --level=err,warn
cat /proc/cmdline          # parameters you booted with
uname -r                   # running kernel version
```
Speed analysis:
```bash
systemd-analyze                     # total boot time
systemd-analyze blame | head        # slowest units
systemd-analyze critical-chain      # what blocks what
```

### 4. Targets
```bash
systemctl get-default
sudo systemctl set-default multi-user.target     # boot to text mode
sudo systemctl isolate rescue.target             # switch now (careful!)
```

---

## 🛠 Hands-on lab (read-only tour: safe)

```bash
uname -r                            # which kernel?
cat /proc/cmdline                   # boot parameters
ls /boot                            # vmlinuz-*, initrd.img-*, grub/
ls /sys/firmware/efi 2>/dev/null && echo "UEFI boot" || echo "BIOS boot (or VM/WSL)"
systemd-analyze
systemd-analyze blame | head -n 5
journalctl -b -p warning --no-pager | tail -n 20
dmesg -T | grep -iE "usb|eth|nvme|sd[a-z]" | head
systemctl get-default
lsinitramfs /boot/initrd.img-$(uname -r) | head   # see what's inside the tool shed
```
Persistent journal (so you can read *previous* boots):
```bash
sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald
```
After your next reboot try `journalctl --list-boots`.

> Inside WSL or containers some of these (GRUB, ESP) don't exist. That's normal; use a real VM to see the whole chain.

---

## 🧠 Cheat-sheet
| Symptom | Likely gate | Tool |
|---------|-------------|------|
| Nothing on screen | firmware | BIOS/UEFI setup |
| "No bootable device" | boot loader / disk order | rescue USB, reinstall GRUB |
| Drops to `initramfs` prompt | root disk not found | check fstab/UUID, fsck |
| Hangs on service | systemd | `systemd-analyze`, `journalctl -b` |
| Slow boot | services | `systemd-analyze blame` |

## 🎯 Challenge
Find the 3 slowest units of your boot and look up what each does. Then find the first kernel error or warning in `dmesg` and explain it in your own words.

# 09 · Storage Docks 🚢 (Disks and Filesystems)

## 🎬 Story
At the Storage Docks, ships (disks) arrive empty. They're useless until Nova **builds shelves** (a **filesystem**), **numbers every item** (**inodes**), and **connects the ship to the city's tree** (**mount**). When the dock is crowded, Nova can borrow space from a warehouse floor (**swap**) or **glue several ships into one giant ship** (**LVM**).

> 🧪 **Safety:** all labs below use **fake disks** (ordinary files attached with `losetup`). They cannot touch your real disk.

---

## 📖 Concepts

### 1. Inodes: the library catalogue
Each file = **data blocks** + one **inode** (a record with owner, permissions, size, block locations). **The file name lives in the directory, not in the inode** (that's why hard links work).
- You can run out of inodes (millions of tiny files) while still having free space: `df -i`.
- `stat file` shows its inode.

### 2. Filesystems
A filesystem is the organisation scheme on a partition.
| FS | Notes |
|----|-------|
| ext4 | the reliable default |
| XFS | great for big files/servers (RHEL default) |
| Btrfs / ZFS | snapshots, checksums, built-in volume features |
| tmpfs | lives in RAM |
| FAT32 / exFAT / NTFS | USB sticks, Windows compat |

Tools: `lsblk` (see disks), `blkid` (UUIDs), `mkfs.ext4` (format), `fsck` (repair, only when unmounted).

### 3. Mounts
Linux has no `D:`. You **attach** a filesystem to a folder (the **mount point**).
```bash
sudo mount /dev/sdb1 /mnt/data
sudo umount /mnt/data
findmnt                 # tree of mounts
```
Make it permanent: a line in `/etc/fstab` (use the **UUID**, not `/dev/sdb1`):
```
UUID=1234-abcd  /mnt/data  ext4  defaults  0  2
```
Test before rebooting: `sudo mount -a` (errors here beat an unbootable machine).

### 4. Swap
Overflow space for RAM pages. Slow (disk) but prevents crashes. Can be a partition or a file.

### 5. Adding disks (flow)
`attach disk` → `lsblk` finds it → `partition` (fdisk/parted) → `mkfs` → `mount` → `fstab`.

### 6. LVM (Logical Volume Manager)
Layers of flexibility:
```
Physical Volumes (PV: disks) → Volume Group (VG: pool) → Logical Volumes (LV: what you format)
```
Benefit: **resize on the fly**, span many disks, snapshots.

---

## 🛠 Hands-on lab

### A. Fake disk → filesystem → mount
```bash
cd ~/serverville
truncate -s 100M disk1.img
sudo losetup -f --show disk1.img        # prints e.g. /dev/loop5  (remember it!)
DEV=/dev/loop5                          # <- use YOUR number
sudo mkfs.ext4 $DEV
sudo mkdir -p /mnt/dock1
sudo mount $DEV /mnt/dock1
df -h /mnt/dock1 ; df -i /mnt/dock1     # space and inodes
echo "cargo" | sudo tee /mnt/dock1/cargo.txt
lsblk -f | grep loop
sudo umount /mnt/dock1
sudo losetup -d $DEV
```

### B. Swap file
```bash
sudo fallocate -l 256M /swapfile-lab
sudo chmod 600 /swapfile-lab
sudo mkswap /swapfile-lab
sudo swapon /swapfile-lab
swapon --show ; free -h
sudo swapoff /swapfile-lab && sudo rm /swapfile-lab
```

### C. LVM with two fake disks
```bash
sudo apt install -y lvm2
truncate -s 200M d1.img d2.img
L1=$(sudo losetup -f --show d1.img) ; L2=$(sudo losetup -f --show d2.img)
sudo pvcreate $L1 $L2
sudo vgcreate vg_lab $L1 $L2
sudo lvcreate -L 250M -n lv_data vg_lab      # bigger than one disk!
sudo mkfs.ext4 /dev/vg_lab/lv_data
sudo mount /dev/vg_lab/lv_data /mnt/dock1
df -h /mnt/dock1
sudo lvextend -L +100M -r /dev/vg_lab/lv_data   # grow online (-r resizes the fs)
df -h /mnt/dock1
# cleanup
sudo umount /mnt/dock1
sudo lvremove -y vg_lab/lv_data ; sudo vgremove vg_lab ; sudo pvremove $L1 $L2
sudo losetup -d $L1 $L2 ; rm d1.img d2.img
```
(If `lvextend` complains about space, the VG is nearly full: shrink the numbers or add a 3rd fake disk with `vgextend`.)

---

## 🧠 Cheat-sheet
| Task | Command |
|------|---------|
| See disks | `lsblk -f` |
| Free space / inodes | `df -h` / `df -i` |
| Format | `mkfs.ext4 dev` |
| Mount / unmount | `mount` / `umount` |
| Persist | `/etc/fstab` (UUID) + `mount -a` |
| Swap | `mkswap` → `swapon` |
| LVM | `pvcreate` → `vgcreate` → `lvcreate` |

## 🎯 Challenge
Create a fake 300 MB disk, format it with XFS (`mkfs.xfs`), mount it, fill it with 1000 empty files (`touch f{1..1000}`), and compare `df -i` before/after. Clean up.

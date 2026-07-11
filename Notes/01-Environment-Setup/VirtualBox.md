# VirtualBox (Linux VM on any OS)

## What is it?
VirtualBox is free virtualization software — it runs a full Linux OS inside a "virtual machine" on top of Windows/Mac/Linux.

## Why care?
Unlike WSL, a VirtualBox VM is a *complete, isolated* OS — good for testing things that touch the kernel deeply, or if you're not on Windows.

## Setup
1. Install VirtualBox: https://www.virtualbox.org/wiki/Downloads
2. Download Ubuntu Desktop ISO
3. New VM:
   - Type: Linux, Version: Ubuntu (64-bit)
   - RAM: 4096 MB minimum
   - Disk: 25 GB+ (dynamically allocated)
4. Settings → System → Processor → give it 2+ CPU cores
5. Settings → Display → Enable 3D acceleration, 128MB video memory
6. Start VM → attach the ISO → install like a normal OS

## Shared clipboard/folders (quality of life)
After install: Devices → Insert Guest Additions CD → run the installer inside the VM → reboot. Then enable:
- Devices → Shared Clipboard → Bidirectional
- Devices → Shared Folders → add your host folder

## Snapshots (very useful!)
Before risky experiments (e.g., practicing `rm -rf`, breaking permissions):
```
Machine → Take Snapshot
```
Restore instantly if you break something — treat this as your safety net while learning.

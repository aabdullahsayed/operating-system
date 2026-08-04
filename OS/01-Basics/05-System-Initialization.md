# System Initialization

## Overview

## Key Concepts

## Explanation

## Example

## Advantages

## Disadvantages

## Interview Questions

## Summary

| Step                                             | What Happens                                                                            | Key Terms                                  | Brain Hook                                                                                                                             |
| ------------------------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Power Supply** *(Alarm clock rings)*        | PSU sends electricity to motherboard, CPU, RAM, storage, fans                           | PSU, Motherboard, CPU, RAM, SSD/HDD        | **Analogy:** Like plugging in your phone charger. The PSU is the computer's heart. **Mnemonic:** **P**ower = **P**ulse.                |
| **2. BIOS/UEFI & POST** *(Checking body parts)*  | Firmware runs Power-On Self-Test. Checks RAM, CPU, video, storage. Broken? → beep codes | BIOS, UEFI, **POST**, MBR, GPT             | **Analogy:** You wake up and check: Can I see? Can I move? **Mnemonic:** **P**ower **O**n **S**elf **T**est = morning roll call.       |
| **3. Boot Loader** *(Finding morning routine)*   | Finds bootable device, loads tiny program that will load the OS kernel                  | MBR, GPT, ESP, GRUB, Boot Manager          | **Analogy:** Brain remembers "brush teeth, then shower." It knows WHERE the routine is. **Mnemonic:** **B**oot loader = **B**ridge.    |
| **4. Kernel & Init** *(Brain turns on)*          | Kernel loaded into RAM. Manages CPU, memory, drivers. Starts init/systemd               | **Kernel**, Init, Systemd, Runlevel        | **Analogy:** Kernel = conscious brain waking up. Init = autopilot habits. **Mnemonic:** **K**ernel = **K**ing. **Init** = **In**itial. |
| **5. Services & Daemons** *(Autopilot running)*  | Background services launch: networking, printing, security, display manager             | Daemon, X Server, Wayland, Display Manager | **Analogy:** Body runs digestion, heartbeat automatically. **Mnemonic:** Daemon = friendly ghost. **D**iligent **A**nd **E**fficient.  |
| **6. User Login & Desktop** *(You take control)* | Desktop environment loads. You can now run apps and interact                            | Desktop Env, GNOME, KDE, Finder            | **Analogy:** Finally out of bed, dressed, ready for your to-do list. **Mnemonic:** **D**esktop = **D**estination.                      |

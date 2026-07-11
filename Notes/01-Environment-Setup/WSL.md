# WSL (Windows Subsystem for Linux)

## What is it?
WSL lets you run a real Linux kernel (WSL2) directly inside Windows — no VM, no dual boot. It's the fastest way for a Windows-based SDE to get a Linux dev environment.

## Why care?
Most companies expect you to be comfortable in a Linux terminal. WSL gives you that without leaving Windows. VS Code integrates with it natively (`Remote - WSL` extension).

## Install (Windows 10/11)
Open PowerShell **as Administrator**:
```powershell
wsl --install
```
This installs WSL2 + Ubuntu by default. Restart when prompted.

Check version:
```powershell
wsl --list --verbose
```

Set a specific distro:
```powershell
wsl --install -d Ubuntu-22.04
```

## Using it
```powershell
wsl          # enter Linux shell
```
Your Windows files are accessible at `/mnt/c/...` inside WSL.

## VS Code integration
Install the **"WSL"** extension in VS Code, then run `code .` from inside your WSL terminal — VS Code opens connected to Linux, but you keep the Windows GUI.

## Common issue
If `wsl --install` fails, enable manually:
```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
Then restart and retry.

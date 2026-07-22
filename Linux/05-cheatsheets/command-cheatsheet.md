# Command Cheatsheet

## Navigation
| Command | Purpose |
|---|---|
| `pwd` | print working directory |
| `cd path` | change directory |
| `ls -la` | list all files, long format |
| `find . -name "*.txt"` | find files by name |
| `locate file` | fast indexed search |
| `which cmd` | show path to a command |

## Files
| Command | Purpose |
|---|---|
| `touch file` | create empty file |
| `mkdir -p a/b/c` | create nested dirs |
| `cp -r src dst` | copy recursively |
| `mv old new` | move/rename |
| `rm -rf dir` | force delete recursively |
| `ln -s target link` | symlink |
| `du -sh dir` | folder size |
| `df -h` | disk space |

## Viewing & editing
| Command | Purpose |
|---|---|
| `cat file` | dump to screen |
| `less file` | scrollable pager |
| `head -n 20 file` | first 20 lines |
| `tail -f file` | follow live |
| `nano file` / `vim file` | edit |

## Permissions
| Command | Purpose |
|---|---|
| `chmod 755 file` | set rwxr-xr-x |
| `chmod +x file` | add execute |
| `chown user:group file` | change ownership |

## Text processing
| Command | Purpose |
|---|---|
| `grep -rn "pattern" .` | recursive search, line numbers |
| `sed -i 's/a/b/g' file` | in-place replace |
| `awk '{print $1}' file` | print column 1 |
| `sort \| uniq -c` | count unique lines |
| `cut -d',' -f1,3 file` | extract CSV columns |

## Processes
| Command | Purpose |
|---|---|
| `ps aux` | list processes |
| `top` / `htop` | live process viewer |
| `kill PID` / `kill -9 PID` | terminate |
| `jobs` / `fg` / `bg` | job control |
| `nohup cmd &` | survive terminal close |

## Networking
| Command | Purpose |
|---|---|
| `ip addr` | show interfaces/IPs |
| `ping -c 4 host` | test connectivity |
| `curl -I url` | fetch headers |
| `ss -tulpn` | listening ports |
| `ssh user@host` | remote login |
| `scp file user@host:path` | secure copy |

## System
| Command | Purpose |
|---|---|
| `systemctl status svc` | service status |
| `journalctl -u svc -f` | follow service logs |
| `free -h` | memory usage |
| `uptime` | load average |
| `apt install pkg` | install a package |

## Users
| Command | Purpose |
|---|---|
| `useradd -m -s /bin/bash user` | create user |
| `usermod -aG group user` | add to group |
| `sudo -i` | root shell |
| `su - user` | switch user |

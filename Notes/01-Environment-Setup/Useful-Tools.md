# Useful Tools Every SDE Should Install

## Why care?
The default terminal is bare-bones. These tools make daily Linux work 10x faster and are common in real dev setups.

## Must-haves
```bash
sudo apt update && sudo apt install -y \
  git curl wget vim htop tree net-tools build-essential
```

| Tool | What it does |
|---|---|
| `git` | version control |
| `curl` / `wget` | download files / test APIs |
| `vim` / `nano` | terminal text editors |
| `htop` | interactive process/resource monitor (nicer than `top`) |
| `tree` | visualize directory structure |
| `net-tools` | gives you `netstat`, `ifconfig` |
| `build-essential` | gcc, make — needed to compile C programs |

## Nice-to-haves
```bash
sudo apt install -y jq tmux ripgrep fzf ncdu
```
- `jq` — parse/format JSON in the terminal (huge for API work)
- `tmux` — terminal multiplexer, keep sessions alive over SSH
- `ripgrep` (`rg`) — blazing-fast code search
- `fzf` — fuzzy finder for files/history
- `ncdu` — visual disk usage analyzer

## Editor setup
Install VS Code, then for WSL/remote work add the **"Remote Development"** extension pack — lets you edit Linux files with a full GUI editor.

## Verify everything works
```bash
git --version
htop        # press q to quit
tree -L 2
```

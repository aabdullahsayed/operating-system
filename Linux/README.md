# 🐧 The Interactive Linux Guide — Beginner to Advanced

A self-paced, hands-on Linux course written entirely in Markdown. Every
chapter mixes explanation, real commands to run in your own terminal, and
"Try It Yourself" checkboxes + quizzes so you actually practice instead of
just reading.

## How to use this guide

1. Open a terminal (any real Linux machine, a VM, WSL, or a Docker
   container like `docker run -it ubuntu bash` all work fine).
2. Read a chapter, then **actually type the commands** — don't copy-paste
   blindly, typing builds muscle memory.
3. Tick the `- [ ]` checkboxes as you complete each exercise (most
   Markdown editors, Obsidian, VS Code, and GitHub all render these as
   clickable checkboxes).
4. Try the quiz at the end of each chapter. Answers are hidden inside
   `<details>` spoiler tags so you can't accidentally see them.
5. Move to the next numbered file only once you're comfortable.

## Learning path

| Stage | Folder | What you'll learn |
|---|---|---|
| 0 | `00-start-here/` | Setting up an environment, how the course works |
| 1 | `01-beginner/` | Navigation, files, permissions, editors, package managers |
| 2 | `02-intermediate/` | Shell mechanics, text processing, processes, users, networking, scripting |
| 3 | `03-advanced/` | Advanced scripting, sysadmin, security, performance, automation, containers |
| 4 | `04-exercises-and-quizzes/` | Mixed practice labs + a final capstone project |
| 5 | `05-cheatsheets/` | Fast lookup references for commands, shortcuts, permissions |

## Folder contents

```
linux-guide/
├── README.md                     ← you are here
├── 00-start-here/
│   └── 01-getting-started.md
├── 01-beginner/
│   ├── 01-introduction-to-linux.md
│   ├── 02-filesystem-navigation.md
│   ├── 03-file-operations.md
│   ├── 04-permissions-and-ownership.md
│   ├── 05-viewing-and-editing-files.md
│   └── 06-package-management.md
├── 02-intermediate/
│   ├── 01-shell-basics-and-variables.md
│   ├── 02-text-processing-power-tools.md
│   ├── 03-process-management.md
│   ├── 04-users-and-groups.md
│   ├── 05-networking-basics.md
│   └── 06-intro-to-shell-scripting.md
├── 03-advanced/
│   ├── 01-advanced-shell-scripting.md
│   ├── 02-system-administration.md
│   ├── 03-advanced-networking.md
│   ├── 04-security-and-hardening.md
│   ├── 05-performance-and-monitoring.md
│   ├── 06-automation-and-cron.md
│   └── 07-containers-with-docker.md
├── 04-exercises-and-quizzes/
│   ├── 01-beginner-lab.md
│   ├── 02-intermediate-lab.md
│   ├── 03-advanced-lab.md
│   └── 04-capstone-project.md
└── 05-cheatsheets/
    ├── command-cheatsheet.md
    ├── permissions-cheatsheet.md
    └── keyboard-shortcuts.md
```

## Suggested pace

- **Beginner (01-beginner/):** 1 chapter/day, ~30–45 min each
- **Intermediate (02-intermediate/):** 1 chapter every 1–2 days
- **Advanced (03-advanced/):** 1 chapter every 2–3 days, these are denser
- **Exercises:** do the matching lab right after finishing each stage,
  don't save them all for the end

## Conventions used throughout

- `$` at the start of a line means "run this as a normal user"
- `#` at the start of a line means "run this as root / with sudo"
- Lines starting with `→` are expected output or explanation
- `- [ ]` checkboxes are exercises for you to complete
- `<details>` blocks hide quiz answers — click to expand

Good luck, and remember: **the terminal doesn't judge you for typing `man
command` fifty times a day.** That's what it's there for.

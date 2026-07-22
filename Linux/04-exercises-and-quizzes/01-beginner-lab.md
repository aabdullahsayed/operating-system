# Lab 1 — Beginner Practice

Complete this lab after finishing all of `01-beginner/`. No hints given
up front — try each task cold, then check the solution if stuck.

## Scenario

You've just been given a fresh Linux server. Set up a small project
workspace and get comfortable moving around it.

## Tasks

- [ ] Create a directory structure: `project/src`, `project/docs`,
      `project/tests` in one command using `mkdir -p` and brace expansion
      (hint: `mkdir -p project/{src,docs,tests}`)
- [ ] Inside `project/src`, create three files: `main.py`, `utils.py`, `config.py`
- [ ] Inside `project/docs`, create `README.md` containing the line "# My Project"
- [ ] Set permissions so `README.md` is readable by everyone but writable only by you (644)
- [ ] Copy `main.py` into `project/tests` and rename it `test_main.py`
- [ ] List everything in `project/` recursively in long format, showing hidden files
- [ ] Find every `.py` file under `project/` using `find`
- [ ] Check how much disk space the whole `project/` folder uses
- [ ] Create a symlink called `latest_readme` pointing at `project/docs/README.md`
- [ ] Delete `config.py`, then confirm it's gone with `ls`
- [ ] Install `tree` via your package manager and use it to print the
      whole project structure as a tree

<details>
<summary>Full solution walkthrough</summary>

```bash
$ mkdir -p project/{src,docs,tests}
$ touch project/src/{main.py,utils.py,config.py}
$ echo "# My Project" > project/docs/README.md
$ chmod 644 project/docs/README.md
$ cp project/src/main.py project/tests/test_main.py
$ ls -laR project/
$ find project/ -name "*.py"
$ du -sh project/
$ ln -s project/docs/README.md latest_readme
$ rm project/src/config.py
$ ls project/src/
$ sudo apt install -y tree
$ tree project/
```
</details>

## Self-check quiz

**Q1.** What flag makes `mkdir` create nested parent directories that
don't exist yet?

<details><summary>Answer</summary>`-p`</details>

**Q2.** What permission number corresponds to "owner read+write, everyone else read-only"?

<details><summary>Answer</summary>`644`</details>

**Q3.** How is a symlink different from a copy of a file?

<details><summary>Answer</summary>
A symlink is just a pointer to the original file's path — it has no
independent content and breaks if the target moves or is deleted. A copy
is an entirely independent file with its own content.
</details>

---
Continue to `02-intermediate-lab.md` after finishing `02-intermediate/`.

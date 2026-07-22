# 1.5 — Viewing and Editing Files

## Viewing file contents

```bash
$ cat file.txt          # dump entire file to screen
$ less file.txt          # scrollable pager (q to quit, / to search)
$ head file.txt           # first 10 lines
$ head -n 20 file.txt      # first 20 lines
$ tail file.txt            # last 10 lines
$ tail -f logfile.log       # follow a file live, e.g. watching logs
$ wc -l file.txt            # count lines
```

`less` is preferred over `cat` for large files — it doesn't load the
whole thing into your terminal at once, and you can search with `/word`
then jump between matches with `n` / `N`.

## Editing files: nano vs vim

### nano — beginner friendly

```bash
$ nano file.txt
```
- Shortcuts are shown at the bottom of the screen (`^O` = Ctrl+O to save,
  `^X` = Ctrl+X to exit)
- Great for quick edits, no learning curve

### vim — the power tool

```bash
$ vim file.txt
```

Vim has **modes**. This trips up every beginner, so memorize this:

| Mode | How to enter | What it does |
|---|---|---|
| Normal | `Esc` | navigate, run commands (default mode) |
| Insert | `i` | actually type text |
| Command | `:` (from Normal mode) | save, quit, search/replace |

Survival kit:

```
i         → enter Insert mode to type
Esc       → back to Normal mode
:w        → save
:q        → quit
:wq       → save and quit
:q!       → quit WITHOUT saving (discard changes)
dd        → delete current line (Normal mode)
/word     → search for "word"
```

> The most-searched Linux question of all time is basically "how do I
> exit vim." Now you know: `Esc` then `:q!`.

## Try It Yourself

- [ ] Create a file with `nano notes.txt`, type a sentence, save with
      Ctrl+O, exit with Ctrl+X
- [ ] Open the same file with `vim notes.txt`, press `i`, add another
      line, press `Esc`, then `:wq`
- [ ] Run `cat notes.txt` to confirm both edits are there
- [ ] Create a longer file with `seq 1 100 > numbers.txt`, then try
      `head numbers.txt`, `tail numbers.txt`, and `less numbers.txt`
      (search inside `less` for "50" using `/50`)

## Quiz

**Q1. In vim, how do you save and quit in one command?**

<details>
<summary>Show answer</summary>
`:wq` (from Normal mode, after pressing Esc if you were in Insert mode)
</details>

**Q2. What's the difference between `cat` and `less` for viewing a 10,000-line file?**

<details>
<summary>Show answer</summary>
`cat` dumps the entire file to the terminal at once, which is
unmanageable for large files. `less` opens it as a scrollable, searchable
pager and only renders what's on screen, making it far better for large
files or logs.
</details>

**Q3. What command lets you watch a log file update in real time?**

<details>
<summary>Show answer</summary>
`tail -f logfile.log`
</details>

---
Next: `06-package-management.md`

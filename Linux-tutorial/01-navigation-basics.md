# 01 · Terminal Town 🏘️ (Navigation Basics)

## 🎬 Story
Nova steps off the train into **Terminal Town**. There are no signs, no buttons, no mouse. Just a blinking cursor, like a shopkeeper waiting: *"What do you want?"*

In Terminal Town you talk. You type a command, press Enter, and the city answers. Once you can walk its streets, every other district is easy.

---

## 📖 Concepts

### 1. Where am I? (Basic commands)
Think of the shell as a tour guide.

| Question | Command |
|----------|---------|
| Where am I? | `pwd` (print working directory) |
| What's here? | `ls` (try `ls -l`, `ls -a`, `ls -lh`) |
| Take me there | `cd /path` |
| Take me home | `cd` or `cd ~` |
| Go up one street | `cd ..` |
| Go back where I was | `cd -` |

**Absolute vs relative paths:**
- Absolute = full address from the root, starts with `/` → `/home/nova/serverville`
- Relative = directions from where you stand → `../docs`

### 2. Creating, moving, deleting
- `mkdir name` make a folder (`mkdir -p a/b/c` makes the whole chain)
- `touch file` create an empty file (or update its timestamp)
- `mv old new` move **or rename**
- `rm file` delete a file (**no recycle bin!**)
- `rm -r folder` delete a folder and everything inside
- `rmdir folder` delete only if empty

> 💡 Linux deletes are permanent. Habit: use `rm -i` (asks first) while learning.

### 3. Directory hierarchy overview
Everything hangs from one tree whose trunk is `/`.

```
/            the root of everything
├── home     your stuff (/home/nova)
├── etc      settings (text files)
├── var      things that change (logs!)
├── usr      installed programs
├── bin      essential commands
├── tmp      scratch space
├── dev      devices as files
└── proc     live kernel info
```
*(See your Excalidraw map, section 7, for the full picture.)*

### 4. Editing files: Vim vs Nano
Terminal Town has two notebooks.

**Nano**: friendly. Type normally. Commands shown at the bottom.
- Save: `Ctrl+O`, Enter. Exit: `Ctrl+X`.

**Vim**: powerful but has *modes* (this is the only hard part).
- `i` → Insert mode (type text). `Esc` → back to Normal mode.
- Save + quit: `Esc`, then `:wq` Enter. Quit without saving: `:q!`
- Normal-mode superpowers: `dd` delete line, `yy` copy line, `p` paste, `/word` search, `u` undo.

> 🧠 Analogy: Vim is a piano. Nano is a notepad. Learn Nano today, Vim over a few weeks (`vimtutor` is a 30-minute guided lesson).

### 5. Shell basics
**Command path.** When you type `ls`, who finds it? The variable **`PATH`**: a list of folders the shell searches in order.
```bash
echo $PATH
which ls       # shows where ls actually lives
type cd        # cd is a shell builtin, not a file
```

**Environment variables.** Named notes the shell and programs can read.
```bash
echo $HOME $USER $SHELL
export GREETING="hello Serverville"
echo $GREETING
env | less     # all of them
```
(They vanish when you close the terminal unless you put them in `~/.bashrc`.)

**Command help.** Never memorise flags.
```bash
ls --help | less
man ls          # the manual (q to quit, / to search)
man -k copy     # search manuals by keyword
```

**Redirects.** Send output somewhere else.
| Symbol | Meaning |
|--------|---------|
| `>` | write output to file (overwrites) |
| `>>` | append to file |
| `<` | read input from file |
| `2>` | send errors to file |

**Super user.** `root` can do anything. `sudo` = "run this one command as root, please."
```bash
sudo apt update     # example
```
> Rule: never stay logged in as root. Borrow its power one command at a time.

---

## 🛠 Hands-on lab (15 min)

```bash
cd ~/serverville
mkdir -p town/{market,library,docks}      # brace expansion makes 3 folders
ls town
cd town/library
touch book1.txt book2.txt
echo "Once upon a time" > book1.txt
echo "in Serverville" >> book1.txt
cat book1.txt                              # shows two lines
mv book2.txt novel.txt                     # rename
mv novel.txt ../docks/                     # move
ls ../docks
cd ~/serverville
tree town 2>/dev/null || ls -R town        # see the structure
rm -i town/docks/novel.txt                 # answer y
ls /nonexistent 2> errors.txt              # error goes to a file
cat errors.txt
nano town/library/book1.txt                # edit, save, exit
```
Then run `vimtutor` once.

---

## 🧠 Cheat-sheet
| Want to… | Type |
|----------|------|
| Know where I am | `pwd` |
| List details | `ls -lah` |
| Make folders | `mkdir -p a/b` |
| Rename/move | `mv` |
| Delete safely | `rm -i` |
| Read manual | `man cmd` |
| Append to file | `>>` |
| Run as root | `sudo cmd` |

## 🎯 Challenge
Without looking: create `~/serverville/hq/{reports,logs}`, put a file `today.txt` containing your name in `reports`, move it into `logs`, then delete the `reports` folder. Print the result with `ls -R hq`.

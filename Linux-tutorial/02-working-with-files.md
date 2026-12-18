# 02 · The Warehouse 📦 (Working with Files)

## 🎬 Story
Nova opens a giant warehouse. Every box has a **label** saying who may open it. Some boxes need to be **squashed and tied** to fit on a truck. Some have **shortcut signs** pointing to other aisles.

Today Nova learns the warehouse's four skills: permissions, archives, copy/rename, and links.

---

## 📖 Concepts

### 1. File permissions: the lock on every box
```bash
ls -l
-rwxr-xr-- 1 nova staff 120 Dec 18 notes.sh
```
Read it left to right:
```
-   rwx   r-x   r--
│    │     │     └─ others (everyone else)
│    │     └─────── group
│    └───────────── owner (user)
└────────────────── type (- file, d directory, l link)
```
- **r** read = 4, **w** write = 2, **x** execute = 1
- Add them up per group: `rwx`=7, `r-x`=5, `r--`=4 → **754**

```bash
chmod 754 notes.sh      # numeric
chmod u+x notes.sh      # symbolic: give owner execute
chmod go-w notes.sh     # remove write from group+others
chown nova:staff notes.sh   # change owner (needs sudo for others)
```
For a **directory**: `r` = list names, `w` = create/delete inside, `x` = enter it.

### 2. Archiving and compressing
- **Archive** = put many files into one box (`tar`).
- **Compress** = shrink the box (`gzip`, `xz`, `zip`).

```bash
tar -cvf box.tar folder/        # create archive
tar -czvf box.tar.gz folder/    # create + gzip compress
tar -tf box.tar.gz              # peek inside
tar -xzvf box.tar.gz            # extract
tar -xzvf box.tar.gz -C /tmp    # extract somewhere else
zip -r box.zip folder/ ; unzip box.zip
gzip file ; gunzip file.gz
```
Memory trick for tar flags: **c**reate, **x**tract, **t**ell(list), **v**erbose, **f**ile, **z** = gzip.

### 3. Copying and renaming
```bash
cp a.txt b.txt          # copy file
cp -r folder folder2    # copy folder
cp -a src/ backup/      # copy keeping permissions/times
mv a.txt c.txt          # rename (same command as move)
```
Renaming many files? Use a loop (chapter 12) or `rename`.

### 4. Soft links vs hard links: shortcuts
- **Soft link (symlink)** = a signpost pointing at a *path*. If the target is deleted, the sign points to nothing (broken).
- **Hard link** = a second *name* for the same data (same **inode**). Delete one name, the data stays until all names are gone.

```bash
ln -s original.txt shortcut.txt     # soft
ln original.txt twin.txt            # hard
ls -li                              # -i shows inode numbers
```
Same inode number = same data. Different number = different file.

---

## 🛠 Hands-on lab

```bash
cd ~/serverville && mkdir -p warehouse && cd warehouse
echo "secret plans" > plans.txt
ls -l plans.txt
chmod 600 plans.txt            # only me
chmod 644 plans.txt            # everyone can read
chmod 000 plans.txt && cat plans.txt   # Permission denied! (read the error)
chmod 644 plans.txt

# archives
mkdir crate && cp plans.txt crate/ && echo hi > crate/extra.txt
tar -czvf crate.tar.gz crate
tar -tf crate.tar.gz
mkdir unpack && tar -xzf crate.tar.gz -C unpack && ls -R unpack

# links
echo "original data" > a.txt
ln -s a.txt soft.txt
ln a.txt hard.txt
ls -li a.txt soft.txt hard.txt
rm a.txt
cat hard.txt      # still works (data survives)
cat soft.txt      # broken: No such file or directory
```
👉 **Observe:** why did one survive and the other not?

---

## 🧠 Cheat-sheet
| Task | Command |
|------|---------|
| Allow owner to run | `chmod u+x f` |
| Typical file / script / private | `644` / `755` / `600` |
| tar+gzip create / extract | `tar -czvf` / `tar -xzvf` |
| Copy folder | `cp -r` |
| Soft / hard link | `ln -s` / `ln` |
| Show inode | `ls -i` |

## 🎯 Challenge
Make a script `hello.sh` containing `echo hi`, make it executable with `chmod`, run it with `./hello.sh`, then pack it with 2 other files into `bundle.tar.gz` and list the archive contents without extracting.

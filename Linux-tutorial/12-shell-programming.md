# 12 · Automation Lab 🤖 (Shell Programming)

## 🎬 Story
Nova is tired of typing the same ten commands every morning. In the **Automation Lab**, she writes a **recipe card** (a script) once and lets the city run it forever. A recipe has **ingredients** (variables), **repeated steps** (loops), and **decisions** (conditionals).

---

## 📖 Concepts

### 0. Your first script
```bash
#!/bin/bash              # "shebang": which interpreter runs this
echo "Hello Serverville"
```
Save as `hello.sh`, then `chmod +x hello.sh && ./hello.sh`.
Good habit: add `set -euo pipefail` near the top (stop on errors, undefined variables, broken pipes).

### 1. Literals: the text you type directly
```bash
echo hello                 # plain word
echo "Hi $USER"            # double quotes: variables ARE expanded
echo 'Hi $USER'            # single quotes: EXACT text, nothing expanded
echo "line1\nline2"        # \n not interpreted by default
echo -e "line1\nline2"
echo "Today: $(date +%F)"  # command substitution
```
Numbers are text too; do maths with `$(( ))`: `echo $(( 6 * 7 ))`.

### 2. Variables
```bash
name="Nova"                # NO spaces around =
echo "Hi $name"
echo "${name}ville"        # braces to mark the end of the name
readonly PI=3.14
read -p "Your city? " city # ask the user
echo "$1 $2"               # script arguments; $# count, $@ all of them
echo $?                    # exit code of last command (0 = success)
```
**Always quote** `"$var"` (spaces in values break things otherwise).

### 3. Conditionals
```bash
if [ "$age" -ge 18 ]; then
  echo "adult"
elif [ "$age" -ge 13 ]; then
  echo "teen"
else
  echo "child"
fi
```
Tests: numbers `-eq -ne -lt -le -gt -ge`; strings `= != -z (empty) -n (not empty)`; files `-f (is file) -d (is dir) -e (exists) -r -w -x`.
Shortcuts: `cmd1 && cmd2` (run 2 if 1 worked), `cmd1 || cmd2` (run 2 if 1 failed).
`case`:
```bash
case "$1" in
  start) echo starting ;;
  stop)  echo stopping ;;
  *)     echo "usage: $0 start|stop" ;;
esac
```

### 4. Loops
```bash
for city in Dhaka Paris Tokyo; do echo "Hello $city"; done
for i in {1..5}; do echo $i; done
for f in *.txt; do echo "found $f"; done
i=0; while [ $i -lt 3 ]; do echo "i=$i"; i=$((i+1)); done
while read -r line; do echo "> $line"; done < file.txt
```
Functions:
```bash
greet() { echo "Hello $1"; }
greet Nova
```

---

## 🛠 Hands-on lab: three real scripts

### Script A: batch rename
```bash
cd ~/serverville && mkdir -p lab12 && cd lab12 && touch a.txt b.txt c.txt
cat > rename.sh <<'EOF'
#!/bin/bash
set -euo pipefail
for f in *.txt; do
  mv -- "$f" "backup_$f"
  echo "renamed $f"
done
EOF
chmod +x rename.sh && ./rename.sh && ls
```

### Script B: disk watchdog
```bash
cat > diskcheck.sh <<'EOF'
#!/bin/bash
set -euo pipefail
LIMIT=${1:-80}
USAGE=$(df / --output=pcent | tail -n 1 | tr -dc '0-9')
if [ "$USAGE" -ge "$LIMIT" ]; then
  echo "WARNING: / is ${USAGE}% full (limit ${LIMIT}%)"
  exit 1
else
  echo "OK: / is ${USAGE}% full"
fi
EOF
chmod +x diskcheck.sh && ./diskcheck.sh && ./diskcheck.sh 1 ; echo "exit code: $?"
```

### Script C: guess the number
```bash
cat > guess.sh <<'EOF'
#!/bin/bash
secret=$(( RANDOM % 10 + 1 ))
until [ "${guess:-0}" -eq "$secret" ]; do
  read -p "Guess 1-10: " guess
done
echo "You got it!"
EOF
chmod +x guess.sh && ./guess.sh
```
Debug any script with `bash -x script.sh` (prints each command as it runs) and lint with `shellcheck script.sh` (`sudo apt install shellcheck`).

---

## 🧠 Cheat-sheet
| Concept | Syntax |
|---------|--------|
| Variable | `x=5` then `"$x"` |
| Command result | `$(cmd)` |
| Math | `$((a + b))` |
| If | `if [ cond ]; then … fi` |
| For | `for i in list; do … done` |
| While | `while [ cond ]; do … done` |
| Exit code | `$?`, `exit 1` |
| Debug | `bash -x` |

## 🎯 Challenge
Write `backup.sh <folder>` that: checks the folder exists (else prints usage and exits 1), creates `backup_YYYY-MM-DD.tar.gz` of it, and prints the size of the archive.

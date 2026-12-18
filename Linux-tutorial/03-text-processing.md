# 03 · Pipe Plant 🏭 (Text Processing)

## 🎬 Story
Serverville's biggest factory is the **Pipe Plant**. Raw text (logs, lists, CSVs) rolls in on a conveyor belt. Small machines (`sort`, `cut`, `grep`…) each do **one job**. Nova snaps them together with **pipes** and out comes exactly the answer wanted.

The Unix secret: *small tools + pipes = superpowers.*

---

## 📖 Concepts

### 1. The three streams: stdin, stdout, stderr
Every program has three pipes attached:
| Stream | Number | Default | Meaning |
|--------|--------|---------|---------|
| stdin | 0 | keyboard | input |
| stdout | 1 | screen | normal output |
| stderr | 2 | screen | error messages |

```bash
cmd > out.txt          # stdout to file
cmd 2> err.txt         # stderr to file
cmd > all.txt 2>&1     # both to same file
cmd 2>/dev/null        # throw errors away (/dev/null = black hole)
```

### 2. Pipe `|` and tee
`cmd1 | cmd2` = stdout of cmd1 becomes stdin of cmd2.
`tee` = a T-junction: writes to a file **and** passes along.
```bash
ls -l | wc -l
dmesg | tee kernel.txt | grep -i usb
```

### 3. The machines
| Tool | Job | Example |
|------|-----|---------|
| `head` / `tail` | first / last lines | `tail -n 20 f`, `tail -f log` (follow live) |
| `wc` | count lines/words/bytes | `wc -l f` |
| `nl` | number lines | `nl f` |
| `sort` | sort lines | `sort -n`, `sort -r`, `sort -k2` |
| `uniq` | remove adjacent duplicates (sort first!) | `sort f \| uniq -c` |
| `cut` | pick columns | `cut -d',' -f1,3 f.csv` |
| `paste` | glue files side by side | `paste a.txt b.txt` |
| `join` | database-style join on a key (inputs sorted) | `join a.txt b.txt` |
| `tr` | swap/delete characters | `tr 'a-z' 'A-Z'`, `tr -d '\r'` |
| `split` | cut a big file into pieces | `split -l 100 big.txt part_` |
| `expand` / `unexpand` | tabs ⇄ spaces | `expand -t4 f` |
| `grep` | find lines matching a pattern | `grep -i error f`, `grep -rn "TODO" .` |
| `awk` | mini programming language for columns | `awk '{print $1, $4}' f` |

**grep flags to love:** `-i` ignore case, `-v` invert, `-n` line numbers, `-c` count, `-r` recursive, `-E` extended regex.

**awk in one minute:** it splits each line into `$1 $2 $3…` and runs your action.
```bash
awk '{print $1}' file               # first column
awk '$4 == 200 {c++} END {print c}' # count rows where col4 is 200
awk -F',' '{sum+=$2} END {print sum}' sales.csv
```

---

## 🛠 Hands-on lab: Be the log detective

Create a fake web log:
```bash
cd ~/serverville && mkdir -p plant && cd plant
cat > access.log <<'EOF'
203.0.113.5 GET /index.html 200
198.51.100.7 GET /login 200
203.0.113.5 POST /login 401
203.0.113.5 POST /login 401
192.0.2.44 GET /admin 403
198.51.100.7 GET /index.html 200
203.0.113.5 POST /login 401
192.0.2.44 GET /missing 404
EOF
```
Now answer questions with pipes:
```bash
wc -l access.log                              # how many requests?
awk '{print $1}' access.log | sort | uniq -c | sort -rn   # who calls most?
grep " 401" access.log                        # failed logins
grep -c " 401" access.log                     # how many?
awk '$4 >= 400 {print $1, $3, $4}' access.log # all errors
cut -d' ' -f3 access.log | sort -u            # distinct URLs
tr 'a-z' 'A-Z' < access.log | head -n 2       # shout the first 2 lines
head -n 3 access.log | tee first3.txt | nl    # number them and save
```
Split and glue:
```bash
split -l 3 access.log chunk_ ; ls chunk_*
printf "1 apple\n2 pear\n" > a.txt ; printf "1 red\n2 green\n" > b.txt
join a.txt b.txt      # 1 apple red / 2 pear green
paste a.txt b.txt
```
👉 **Mystery:** which IP looks like it is brute-forcing the login? (Answer: the one with repeated 401s.)

---

## 🧠 Cheat-sheet
```
find lines → grep    pick columns → cut / awk    order → sort
count        → wc    dedupe + count → sort | uniq -c
live logs    → tail -f
chain them   → |
```

## 🎯 Challenge
From `access.log`, print only the **IP addresses that got a 401**, each once, with how many times. (Hint: grep → awk → sort → uniq -c.)

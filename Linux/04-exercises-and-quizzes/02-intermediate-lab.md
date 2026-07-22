# Lab 2 — Intermediate Practice

Complete after finishing all of `02-intermediate/`.

## Scenario

You've been handed a messy web server access log and asked to pull some
insights from it, plus set up a couple of background maintenance tasks.

## Part A — Log analysis pipeline

- [ ] Generate a fake log file for practice:
  ```bash
  for i in $(seq 1 200); do
    ips=("10.0.0.1" "10.0.0.2" "10.0.0.3" "192.168.1.5")
    echo "${ips[$((RANDOM % 4))]} - - [GET /page$((RANDOM % 5))] 200" >> access.log
  done
  ```
- [ ] Find the top 3 most frequent IP addresses in the log
- [ ] Count how many total requests hit `/page1`
- [ ] Use `sed` to replace all `200` status codes with `200 OK` in a
      *copy* of the file (don't destroy your original)
- [ ] Use `awk` to print only the IP address and the requested page,
      space-separated

## Part B — Process and scripting practice

- [ ] Write a script `monitor.sh` that loops forever, printing the
      current memory usage every 5 seconds (use `free -h` and `sleep 5`)
- [ ] Run it in the background with `&`, confirm with `jobs`, then kill it
- [ ] Write a script `backup_check.sh` that takes a directory path as
      `$1`, checks it exists, and exits with code 1 with an error message
      if not, or prints its total size and exits 0 if it does

## Part C — Users, permissions, and networking

- [ ] Create a new user `deploy` with a home directory and a group `deployers`
- [ ] Give `deploy` sudo rights to restart nginx only, without a password prompt
- [ ] Check what's listening on your system with `ss -tulpn`
- [ ] Generate an SSH keypair for `deploy` and show its public key

<details>
<summary>Solution for Part A analysis</summary>

```bash
$ awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -3
$ grep -c "/page1" access.log
$ sed 's/200/200 OK/' access.log > access_annotated.log
$ awk '{print $1, $4}' access.log
```
</details>

<details>
<summary>Solution for backup_check.sh</summary>

```bash
#!/bin/bash
if [ ! -d "$1" ]; then
    echo "Error: $1 is not a directory" >&2
    exit 1
fi
du -sh "$1"
exit 0
```
</details>

## Self-check quiz

**Q1.** Why does `sort | uniq -c | sort -rn` need TWO sort calls?

<details><summary>Answer</summary>
The first sort groups identical lines together so `uniq -c` can count
them correctly (uniq only merges adjacent duplicates). The second sort
then orders those counts numerically in descending order so the most
frequent items appear first.
</details>

**Q2.** What's the risk of running `sed -i` directly on your only copy of an important log file?

<details><summary>Answer</summary>
`-i` overwrites the file in place with no backup — if your substitution
pattern is wrong, you permanently lose the original content unless you
made a copy first (or used `sed -i.bak` to keep a backup).
</details>

---
Continue to `03-advanced-lab.md` after finishing `03-advanced/`.

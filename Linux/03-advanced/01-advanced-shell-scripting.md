# 3.1 — Advanced Shell Scripting

## Strict mode

Start serious scripts with this — it turns silent failures into loud ones:

```bash
#!/bin/bash
set -euo pipefail
# -e: exit immediately if any command fails
# -u: error on use of an undefined variable
# -o pipefail: a pipeline fails if ANY command in it fails, not just the last
```

## Arrays

```bash
fruits=("apple" "banana" "cherry")
echo "${fruits[0]}"          # apple
echo "${fruits[@]}"           # all elements
echo "${#fruits[@]}"            # array length (3)

for fruit in "${fruits[@]}"; do
    echo "$fruit"
done

fruits+=("date")               # append an element
```

## Associative arrays (bash 4+)

```bash
declare -A user_ages
user_ages["alice"]=30
user_ages["bob"]=25

for name in "${!user_ages[@]}"; do
    echo "$name is ${user_ages[$name]}"
done
```

## String manipulation

```bash
str="Hello, World"
echo "${str,,}"          # lowercase → hello, world
echo "${str^^}"           # uppercase → HELLO, WORLD
echo "${str/World/Bash}"    # replace first match → Hello, Bash
echo "${str:0:5}"             # substring → Hello
echo "${#str}"                  # length → 12
echo "${str%%,*}"                 # strip everything from first "," onward → Hello
```

## Error handling & traps

```bash
#!/bin/bash
set -euo pipefail

cleanup() {
    echo "Cleaning up temp files..."
    rm -f /tmp/mytemp_*
}
trap cleanup EXIT          # runs on ANY exit, success or failure

trap 'echo "Error on line $LINENO"' ERR
```

`trap` intercepts signals or script exit and runs your cleanup logic —
essential for scripts that create temp files or lock files.

## Argument parsing with `getopts`

```bash
#!/bin/bash
while getopts "n:v" opt; do
    case $opt in
        n) name="$OPTARG" ;;
        v) verbose=true ;;
        *) echo "Usage: $0 [-n name] [-v]"; exit 1 ;;
    esac
done
echo "Name: ${name:-unset}, Verbose: ${verbose:-false}"
```

```bash
$ ./script.sh -n Alice -v
→ Name: Alice, Verbose: true
```

## Here-documents (heredocs)

```bash
cat <<EOF > config.txt
server_name = myapp
port = 8080
env = production
EOF
```

## Parallelism

```bash
# run tasks in the background, wait for all to finish
for host in server1 server2 server3; do
    ping -c 1 "$host" &
done
wait
echo "All pings complete"

# or use GNU parallel for more control
$ echo -e "task1\ntask2\ntask3" | parallel echo "Running {}"
```

## Debugging scripts

```bash
$ bash -x script.sh          # print every command as it executes
$ set -x                       # turn on tracing mid-script
$ set +x                        # turn tracing back off
```

## Try It Yourself

- [ ] Write a script using `set -euo pipefail` that fails loudly on an
      undefined variable
- [ ] Build an associative array mapping 3 country names to capitals,
      loop over it and print each pair
- [ ] Write a script using `getopts` that accepts `-f filename` and
      `-v` for verbose mode
- [ ] Add a `trap cleanup EXIT` to a script that creates a temp file
      with `mktemp`, and confirm the temp file is removed even if the
      script errors out partway through

<details>
<summary>Solution sketch for the trap exercise</summary>

```bash
#!/bin/bash
set -euo pipefail
tmpfile=$(mktemp)
trap 'rm -f "$tmpfile"; echo "cleaned up $tmpfile"' EXIT

echo "working with $tmpfile"
false   # simulate a failure
echo "this line never runs"
```
</details>

## Quiz

**Q1. What does `set -o pipefail` change about pipeline exit codes?**

<details>
<summary>Show answer</summary>
Without it, a pipeline's exit code is only the exit code of its *last*
command, so `false | true` would report success. With `pipefail`, the
pipeline fails (non-zero exit) if *any* command in it fails.
</details>

**Q2. What's the practical use of `trap ... EXIT`?**

<details>
<summary>Show answer</summary>
It guarantees cleanup code (removing temp files, releasing locks,
closing connections) runs no matter how the script exits — normal
completion, an error with `set -e`, or a signal — preventing leftover
junk or stuck locks.
</details>

**Q3. What does `${str,,}` do to a string in Bash?**

<details>
<summary>Show answer</summary>
It converts the entire string to lowercase (Bash 4+ parameter expansion
syntax). `${str^^}` does the opposite, converting to uppercase.
</details>

---
Next: `02-system-administration.md`

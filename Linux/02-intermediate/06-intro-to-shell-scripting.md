# 2.6 — Intro to Shell Scripting

## Your first script

```bash
#!/bin/bash
# This is a comment
echo "Hello, $USER!"
echo "Today is $(date +%A)"
```

Save as `greet.sh`, then:

```bash
$ chmod +x greet.sh
$ ./greet.sh
```

The `#!/bin/bash` on line 1 is the **shebang** — it tells the OS which
interpreter should run the file.

## Variables and input

```bash
#!/bin/bash
name="World"
echo "Hello, $name"

read -p "Enter your name: " user_input
echo "Nice to meet you, $user_input"
```

## Conditionals

```bash
#!/bin/bash
if [ -f "myfile.txt" ]; then
    echo "File exists"
elif [ -d "myfile.txt" ]; then
    echo "It's a directory, not a file"
else
    echo "Doesn't exist"
fi
```

Common test operators:

| Test | Meaning |
|---|---|
| `-f file` | file exists and is a regular file |
| `-d dir` | directory exists |
| `-z "$var"` | string is empty |
| `-n "$var"` | string is not empty |
| `"$a" == "$b"` | strings equal |
| `"$a" -eq "$b"` | numbers equal |
| `"$a" -gt "$b"` | number a greater than b |

## Loops

```bash
#!/bin/bash
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

for file in *.txt; do
    echo "Found: $file"
done

count=0
while [ $count -lt 5 ]; do
    echo "Count is $count"
    count=$((count + 1))
done
```

## Functions

```bash
#!/bin/bash
greet() {
    local name=$1
    echo "Hello, $name!"
}

greet "Alice"
greet "Bob"
```

`$1`, `$2`, ... are positional arguments to a function (or to the script
itself). `local` keeps a variable scoped to the function.

## Script arguments

```bash
#!/bin/bash
echo "Script name: $0"
echo "First argument: $1"
echo "All arguments: $@"
echo "Number of arguments: $#"
```

```bash
$ ./script.sh hello world
→ Script name: ./script.sh
→ First argument: hello
→ All arguments: hello world
→ Number of arguments: 2
```

## Exit codes

```bash
#!/bin/bash
if [ ! -f "$1" ]; then
    echo "Error: file not found" >&2
    exit 1
fi
echo "File found"
exit 0
```

`exit 0` means success, any non-zero value signals an error — other
scripts and `&&`/`||` chains rely on this.

## Try It Yourself

- [ ] Write a script that takes a filename as `$1` and prints whether it
      exists
- [ ] Write a script with a `for` loop that prints the numbers 1 to 10
- [ ] Write a function `is_even` that takes a number and echoes "even"
      or "odd"
- [ ] Combine them: loop 1 to 10, call `is_even` on each number

<details>
<summary>Full solution for the combined exercise</summary>

```bash
#!/bin/bash
is_even() {
    if [ $(( $1 % 2 )) -eq 0 ]; then
        echo "$1 is even"
    else
        echo "$1 is odd"
    fi
}

for i in $(seq 1 10); do
    is_even "$i"
done
```
</details>

## Quiz

**Q1. What does the shebang line `#!/bin/bash` do?**

<details>
<summary>Show answer</summary>
It tells the operating system which interpreter to use to execute the
rest of the script when it's run directly (e.g. `./script.sh`).
</details>

**Q2. What's the difference between `$1` and `$@` inside a script?**

<details>
<summary>Show answer</summary>
`$1` is just the first positional argument. `$@` expands to all
positional arguments, each preserved as a separate word (useful for
looping over "all the arguments").
</details>

**Q3. Why does `exit 1` (rather than `exit 0`) matter to other scripts calling yours?**

<details>
<summary>Show answer</summary>
Exit codes signal success (0) or failure (non-zero) to the calling
shell. Tools like `&&`, `||`, and CI pipelines check this exit code to
decide whether to continue, stop, or report a failure — a script that
always exits 0 makes error handling impossible for its callers.
</details>

---
🎉 **Intermediate stage complete!** Head to
`04-exercises-and-quizzes/02-intermediate-lab.md`, then move on to
`03-advanced/`.

# 2.1 — Shell Basics and Variables

## Environment vs shell variables

```bash
$ name="Alice"            # shell variable, only visible in this shell
$ echo $name
→ Alice
$ export NAME="Alice"      # environment variable, inherited by child processes
```

Rule of thumb: no spaces around `=`. `name = "Alice"` is a syntax error
in Bash — it will try to run `name` as a command.

## Important built-in variables

```bash
$ echo $HOME       # your home directory
$ echo $PATH        # colon-separated list of dirs the shell searches for commands
$ echo $USER         # your username
$ echo $PWD           # current directory
$ echo $?              # exit code of the LAST command (0 = success)
$ echo $$                # PID of the current shell
```

## `$PATH` — how the shell finds commands

```bash
$ echo $PATH
→ /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

When you type `ls`, the shell searches each of these directories in
order until it finds an executable named `ls`. Add your own scripts
directory:

```bash
$ export PATH="$HOME/bin:$PATH"
```

## Command substitution and quoting

```bash
$ echo "Today is $(date)"          # command substitution
$ echo "Today is `date`"            # older backtick syntax, same thing
$ echo 'Value is $name'              # single quotes: NO expansion, literal text
$ echo "Value is $name"               # double quotes: variables ARE expanded
```

## Pipes and redirection

```bash
$ ls -l | grep ".txt"        # pipe: send output of ls into grep
$ echo "hello" > file.txt      # redirect stdout, OVERWRITE file
$ echo "world" >> file.txt      # redirect stdout, APPEND to file
$ command 2> errors.log           # redirect stderr only
$ command > out.log 2>&1           # redirect both stdout and stderr to same file
$ command < input.txt                # use a file as stdin
```

## Chaining commands

```bash
$ cmd1 && cmd2      # run cmd2 only if cmd1 succeeds (exit code 0)
$ cmd1 || cmd2       # run cmd2 only if cmd1 fails
$ cmd1 ; cmd2         # run cmd2 regardless of cmd1's result
```

## Persisting variables

Shell variables vanish when the shell closes. To make them permanent,
add `export` lines to `~/.bashrc` (interactive shells) or `~/.profile`
(login shells), then reload with `source ~/.bashrc`.

## Try It Yourself

- [ ] Set a variable `greeting="hello there"` and `echo` it
- [ ] Run `echo $PATH` and identify at least 3 directories in it
- [ ] Run `false` (a command that always fails) then `echo $?` — confirm it's non-zero
- [ ] Chain: `mkdir testdir && cd testdir && touch a.txt && ls`
- [ ] Redirect the output of `ls -la /etc` into a file called `etc_listing.txt`
- [ ] Add a line to `~/.bashrc` exporting a variable, then `source ~/.bashrc`
      and confirm it's set

## Quiz

**Q1. What's the difference between single and double quotes in Bash?**

<details>
<summary>Show answer</summary>
Double quotes allow variable/command expansion (`"$name"` becomes its
value). Single quotes treat everything literally — `$name` stays as the
literal text `$name`, no expansion happens.
</details>

**Q2. What does `$?` hold after a command runs?**

<details>
<summary>Show answer</summary>
The exit status (return code) of the most recently executed command.
`0` conventionally means success; any non-zero value means some kind of
failure or error.
</details>

**Q3. What's the difference between `>` and `>>`?**

<details>
<summary>Show answer</summary>
`>` overwrites the target file with new output (destroying whatever was
there). `>>` appends the new output to the end of the file, preserving
existing content.
</details>

---
Next: `02-text-processing-power-tools.md`

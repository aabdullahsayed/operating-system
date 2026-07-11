# gdb (GNU Debugger)

## What is it?
`gdb` is a low-level debugger for compiled programs (C, C++, and other compiled languages) — lets you pause execution, inspect memory/variables, step through code line by line, and analyze crashes.

## Why care?
When a C/C++ program segfaults, `gdb` is how you find exactly which line and why — essential for systems programming, and useful conceptually even if you mostly work in higher-level languages (it explains what your IDE's debugger is doing under the hood).

## Basic workflow
```bash
gcc -g myprogram.c -o myprogram    # -g includes debug symbols (REQUIRED for useful gdb output)
gdb ./myprogram
```

## Common gdb commands (inside the gdb prompt)
```
run                    # start running the program
break main              # set a breakpoint at function "main"
break myfile.c:42         # breakpoint at a specific line
next                       # step over the next line
step                        # step into the next line (enters function calls)
continue                     # resume until next breakpoint or exit
print myvariable               # print a variable's value
backtrace (or bt)                # show the call stack — CRUCIAL for crash analysis
list                                # show source code around current line
quit                                  # exit gdb
```

## Debugging a crash (segfault) — the most common use case
```bash
gdb ./myprogram
(gdb) run
# ... crashes with "Segmentation fault" ...
(gdb) backtrace
```
`backtrace` shows the exact call stack at the moment of the crash — usually pinpoints the buggy line immediately.

## Debugging a core dump (post-mortem, after the crash already happened)
```bash
ulimit -c unlimited          # enable core dumps before running the crashing program
./myprogram                    # crashes, produces a "core" file
gdb ./myprogram core             # load the crash state for inspection
(gdb) backtrace
```

## Practical example
A C service crashes randomly in production. Enable core dumps, reproduce the crash (or wait for it), then `gdb ./service core` + `backtrace` reveals the exact function and line where a null pointer was dereferenced.

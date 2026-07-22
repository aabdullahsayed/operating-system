# Permissions Cheatsheet

## Octal values

| Value | Permission | Symbol |
|---|---|---|
| 0 | none | `---` |
| 1 | execute | `--x` |
| 2 | write | `-w-` |
| 3 | write + execute | `-wx` |
| 4 | read | `r--` |
| 5 | read + execute | `r-x` |
| 6 | read + write | `rw-` |
| 7 | read + write + execute | `rwx` |

## Common combinations

| chmod | Meaning | Typical use |
|---|---|---|
| `644` | owner rw, others r | regular files |
| `600` | owner rw only | private keys, secrets |
| `755` | owner rwx, others r-x | scripts, executables, directories |
| `700` | owner rwx only | private scripts/directories |
| `777` | everyone rwx | ⚠️ almost never correct, avoid |

## Symbolic chmod syntax

```
chmod [ugoa][+-=][rwx] file
```
- `u` owner, `g` group, `o` others, `a` all
- `+` add, `-` remove, `=` set exactly

```bash
$ chmod u+x file      # owner gets execute
$ chmod go-w file       # group and others lose write
$ chmod a=r file          # everyone gets read-only, nothing else
```

## Directory permissions mean something different

For a **directory**:
- `r` = can list contents (`ls`)
- `w` = can create/delete files inside it
- `x` = can `cd` into it / access files inside by name

A directory with `r--` (no execute) lets you see filenames but not
actually access or `cd` into it.

## Special bits

| Bit | Symbolic | Numeric prefix | Effect |
|---|---|---|---|
| setuid | `u+s` | `4xxx` | run as file's owner |
| setgid | `g+s` | `2xxx` | run as file's group / dirs: children inherit group |
| sticky | `+t` | `1xxx` | only owner can delete their own files in shared dir |

```bash
$ chmod 4755 program      # setuid + rwxr-xr-x
$ chmod 1777 /tmp           # sticky bit on a shared world-writable dir
```

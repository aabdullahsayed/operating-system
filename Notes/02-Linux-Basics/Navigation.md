# Navigation

## What is it?
Moving around the filesystem from the terminal using relative and absolute paths.

## Why care?
Speed. SDEs who fumble around directories waste time; knowing shortcuts is a daily productivity win.

## Absolute vs Relative
```bash
cd /home/user/projects     # absolute — always from root
cd projects                # relative — from current dir
cd ..                      # up one level
cd ../..                   # up two levels
cd -                       # go to PREVIOUS directory (super useful!)
cd ~                       # home directory
cd                         # also home directory
```

## Useful navigation combos
```bash
pwd                        # where am I?
ls -la                     # what's here? (including hidden files)
find . -name "*.py"        # find files by name, recursively
find . -type d -name "src" # find directories named "src"
locate filename             # fast search (needs `sudo updatedb` first)
```

## Practice
1. `cd /` then navigate to `/var/log` using a relative path from root.
2. Use `cd -` to bounce back to your home directory.
3. Run `find / -name "*.conf" 2>/dev/null | head -5` to find config files system-wide (the `2>/dev/null` hides permission-denied errors).

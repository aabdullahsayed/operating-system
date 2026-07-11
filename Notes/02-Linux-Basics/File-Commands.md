# File Commands

## What is it?
The core commands to create, view, copy, move, and delete files/folders.

## Why care?
You'll run these hundreds of times a day — muscle memory here saves real time.

## Creating
```bash
touch file.txt          # create empty file / update timestamp
mkdir newdir             # create directory
mkdir -p a/b/c           # create nested directories at once
```

## Viewing
```bash
cat file.txt             # print whole file
less file.txt            # scroll through file (q to quit)
head -n 20 file.txt      # first 20 lines
tail -n 20 file.txt      # last 20 lines
tail -f app.log          # LIVE-follow a growing log file (great for debugging!)
wc -l file.txt           # count lines
```

## Copying / Moving / Deleting
```bash
cp file.txt backup.txt          # copy file
cp -r dir1/ dir2/               # copy directory recursively
mv old.txt new.txt              # rename
mv file.txt /some/other/dir/    # move
rm file.txt                     # delete file
rm -r dir/                      # delete directory
rm -rf dir/                     # force delete, no prompts (DANGEROUS)
```

## Searching inside files
```bash
grep "error" app.log            # find lines containing "error"
grep -i "error" app.log         # case-insensitive
grep -r "TODO" src/             # search recursively across a folder
grep -n "error" app.log         # show line numbers
```

## Practical example
Debugging a crashing service? `tail -f /var/log/myapp.log` in one terminal while reproducing the bug in another — you'll see errors appear live.

# 2.2 — Text Processing Power Tools

These tools are what make the Linux command line feel "magic" once they
click. They're built to be chained together with pipes.

## `grep` — search text

```bash
$ grep "error" logfile.log            # lines containing "error"
$ grep -i "error" logfile.log          # case-insensitive
$ grep -r "TODO" ./src                  # recursive search through a folder
$ grep -v "debug" logfile.log            # invert match: lines NOT containing "debug"
$ grep -n "error" logfile.log             # show line numbers
$ grep -c "error" logfile.log              # count matching lines
$ grep -E "err(or|s)" logfile.log            # extended regex (ERE)
```

## `sed` — stream editor (find & replace)

```bash
$ sed 's/foo/bar/' file.txt            # replace first "foo" per line with "bar"
$ sed 's/foo/bar/g' file.txt            # replace ALL occurrences per line
$ sed -i 's/foo/bar/g' file.txt          # edit the file IN PLACE
$ sed -n '5,10p' file.txt                 # print only lines 5-10
$ sed '/^#/d' file.txt                      # delete lines starting with #
```

## `awk` — column-based text processing

```bash
$ awk '{print $1}' file.txt              # print the first column (whitespace-separated)
$ awk -F: '{print $1}' /etc/passwd        # use ':' as the field separator
$ awk '{print $2, $1}' file.txt            # print column 2 then column 1
$ awk '$3 > 100 {print $0}' data.txt        # print full lines where column 3 > 100
$ awk '{sum += $1} END {print sum}' nums.txt # sum a column of numbers
```

## `cut`, `sort`, `uniq`

```bash
$ cut -d',' -f1,3 data.csv        # extract columns 1 and 3, comma-delimited
$ sort file.txt                    # alphabetical sort
$ sort -n numbers.txt               # numeric sort
$ sort -r file.txt                   # reverse order
$ sort file.txt | uniq                # remove adjacent duplicate lines
$ sort file.txt | uniq -c              # count occurrences of each line
```

## `tr` — translate/delete characters

```bash
$ echo "hello" | tr 'a-z' 'A-Z'      # → HELLO
$ echo "a,b,c" | tr ',' '\n'          # → a / b / c on separate lines
```

## `xargs` — turn stdin into command arguments

```bash
$ find . -name "*.log" | xargs rm         # delete every .log file found
$ echo "file1 file2" | xargs touch          # create both files
$ cat urls.txt | xargs -n1 curl -O            # download every URL, one at a time
```

## Putting it together: a real pipeline

Find the 5 most common IP addresses hitting an nginx access log:

```bash
$ awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
```

Read left to right: extract column 1 (the IP) → sort so duplicates are
adjacent → count each unique line → sort by count descending → take top 5.
This kind of chain is the bread and butter of Linux log analysis.

## Try It Yourself

- [ ] Create a file `fruits.txt` with: apple, banana, apple, cherry, banana, apple (one per line)
- [ ] Use `sort | uniq -c` to count occurrences of each fruit
- [ ] Use `grep -c` to count how many lines contain "apple"
- [ ] Use `sed -i` to replace all "banana" with "mango" in the file
- [ ] Given `/etc/passwd`, use `awk -F:` to print just the usernames (column 1)
- [ ] Write one pipeline combining at least 3 of these tools

<details>
<summary>Sample solution for the fruits exercise</summary>

```bash
$ printf "apple\nbanana\napple\ncherry\nbanana\napple\n" > fruits.txt
$ sort fruits.txt | uniq -c
$ grep -c "apple" fruits.txt
$ sed -i 's/banana/mango/g' fruits.txt
$ awk -F: '{print $1}' /etc/passwd
```
</details>

## Quiz

**Q1. What does `sed -i` do differently from plain `sed`?**

<details>
<summary>Show answer</summary>
`-i` edits the file "in place," writing changes directly back to the
file instead of just printing the modified text to stdout.
</details>

**Q2. In `awk -F: '{print $1}' /etc/passwd`, what does `-F:` do?**

<details>
<summary>Show answer</summary>
It sets the field separator to `:` instead of the default whitespace, so
awk correctly splits each `/etc/passwd` line (which is colon-delimited)
into fields.
</details>

**Q3. Why does `sort | uniq -c` require sorting first?**

<details>
<summary>Show answer</summary>
`uniq` only removes/counts *adjacent* duplicate lines — it doesn't scan
the whole file for duplicates. Sorting first groups identical lines
together so `uniq -c` can count them correctly.
</details>

---
Next: `03-process-management.md`

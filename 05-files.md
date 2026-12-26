# Files

## Recall

- Almost everything is presented as a file: documents, directories, devices.
- Every command has three streams: stdin (0), stdout (1), stderr (2).
- `>` overwrites, `>>` appends, `|` feeds one command's output into the next.
- Hard link = a second name for the same data. Symlink = a pointer to a path, which breaks if the target goes away.

## Commands

```bash
# move around
pwd ; cd /etc ; cd - ; cd ~       # cd - goes back
ls -lah                           # long, hidden, human sizes
ls -lt                            # newest first

# create, copy, move, delete
touch f.txt
mkdir -p a/b/c                    # parents too
cp -a src dst                     # recursive, keeps permissions and times
mv old new                        # move or rename
rm f.txt ; rm -r dir ; rmdir empty
ln -s /real/path link             # symlink

# view
cat f ; tac f                     # tac prints the last line first
less f                            # scroll, / to search, q to quit
more f                            # older pager, less does everything it does
nano f                            # simple editor, Ctrl+O saves, Ctrl+X quits
head -n 20 f ; tail -n 20 f
tail -F app.log                   # follow, survives log rotation
wc -l f                           # count lines

# redirect
cmd > out.txt                     # overwrite
cmd >> out.txt                    # append
cmd > all.txt 2>&1                # stdout and stderr together
cmd | tee out.txt                 # to screen and file

# search
grep -rin "error" /var/log        # recursive, ignore case, line numbers
grep -v "debug" f                 # lines that do NOT match
find /var -name "*.log" -size +100M
find . -type f -mtime -1          # changed in the last day

# archive
tar -czf out.tar.gz dir/          # create
tar -xzf out.tar.gz               # extract
tar -tzf out.tar.gz               # list only
```

## Gotchas

- There is no recycle bin. Run `ls` on a pattern before `rm` on it, and quote variables: `rm -r "$dir"`.
- `sort f > f` empties the file, because the shell truncates it before `sort` runs. Use `sort -o f f`.
- Order matters: `> f 2>&1` sends both to the file. `2>&1 > f` leaves errors on the screen.
- Quote patterns for find: `-name "*.log"`. Unquoted, the shell may expand it first.
- Deleting a log that a process still has open does not free the space. Truncate it with `> app.log`, or restart the process.

## Lab

```bash
mkdir -p /tmp/lab/a/b && cd /tmp/lab
printf 'one\ntwo\nerror: three\n' > app.log
echo "four" >> app.log
tac app.log
grep -n error app.log
ls app.log missing > out.txt 2>&1
cat out.txt                         # both the result and the error
ln app.log hard ; ln -s app.log soft
rm app.log
cat hard                            # still works
cat soft || echo "symlink is broken"
find . -type f
tar -czf /tmp/lab.tar.gz -C /tmp lab && tar -tzf /tmp/lab.tar.gz
```

## Quiz

<details><summary>1. What is the difference between a hard link and a symlink?</summary>

A hard link is another name for the same inode, so the data survives deleting the original name. It cannot cross filesystems or point to directories. A symlink stores a path, can cross filesystems, and breaks if the target is removed.
</details>

<details><summary>2. How do you send both output and errors to one file?</summary>

`cmd > file 2>&1`, or `cmd &> file` in bash.
</details>

<details><summary>3. How do you find files over 1 GB on the root filesystem only?</summary>

`find / -xdev -type f -size +1G`. `-xdev` stops it crossing into other mounts.
</details>

<details><summary>4. What is the difference between tail -f and tail -F?</summary>

`-f` follows the open file. `-F` follows the name, so it reopens the file after log rotation.
</details>

<details><summary>5. How do you count how many lines contain "error"?</summary>

`grep -ci error file`. `-c` counts matching lines, `-i` ignores case.
</details>

---

[Previous: Users and groups](04-users-and-groups.md) · [Home](README.md) · [Next: Vi editor](06-vi.md)

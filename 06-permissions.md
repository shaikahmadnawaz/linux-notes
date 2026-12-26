# Permissions

## Recall

```text
-  rwx  r-x  r--    =  754
|   |    |    |
|   |    |    others  4
|   |    group        5
|   user (owner)      7
type: - file, d directory, l symlink
```

r = 4, w = 2, x = 1. Add them up for each of user, group, others.

| | On a file | On a directory |
|---|---|---|
| `r` | read content | list names |
| `w` | change content | create, delete, rename entries (needs `x` too) |
| `x` | run it | enter it, reach files inside |

| Special bit | Octal | Effect | Example |
|---|---|---|---|
| SUID | 4000 | Program runs as the file's owner | `/usr/bin/passwd` |
| SGID | 2000 | Program runs as the file's group. In a directory, new files inherit the group | Shared team folder |
| Sticky | 1000 | In a directory, only the file's owner, the directory's owner or root can delete | `/tmp` |

umask removes bits from the starting mode: 666 for files, 777 for directories. So `022` gives 644 and 755.

## Commands

```bash
ls -l file ; ls -ld dir
stat -c '%a %U:%G %n' file       # octal, owner, group

chmod 640 file
chmod u+x,g-w,o= file            # symbolic
chmod -R u=rwX,g=rX,o= dir       # capital X: execute for directories, not plain files

chown asha file
chown asha:devs file
chown -R asha:devs dir
chgrp devs file

chmod u+s file                   # SUID
chmod g+s dir                    # SGID
chmod +t dir                     # sticky
find / -xdev -perm -4000 -type f # list SUID programs

umask                            # show
umask 027                        # new files 640, directories 750
```

| Mode | Use for |
|---|---|
| 600 | SSH private keys, secrets |
| 644 | Normal files |
| 755 | Programs, public directories |
| 700 | `~/.ssh`, private directories |
| 2770 | Shared group directory |

## Gotchas

- **Deleting a file needs write on the directory, not on the file.** Interviewers like this one.
- Only the first matching class counts. An owner with `---` is denied even if others have `rwx`.
- To reach a file you need `x` on every parent directory. `namei -l /path/to/file` shows where it breaks.
- `chmod 777` makes the error go away by letting every user change the file. Find out which user the process runs as and fix the owner or group.
- Linux ignores SUID on scripts.
- Capital `S` or `T` in `ls -l` means the special bit is set but the execute bit under it is not.
- Root bypasses read and write checks, so test access as the real user: `sudo -u asha cat file`.

## Lab

```bash
groupadd devs ; useradd -m -G devs asha ; useradd -m -G devs ravi
mkdir /srv/team && chgrp devs /srv/team && chmod 2770 /srv/team
su asha -c 'echo hi > /srv/team/note'
ls -l /srv/team                       # group is devs, thanks to SGID
su ravi -c 'rm -f /srv/team/note' && echo "ravi deleted asha's file"
chmod +t /srv/team
su asha -c 'echo hi > /srv/team/note'
su ravi -c 'rm -f /srv/team/note' || echo "sticky bit blocked it"
stat -c '%a %U:%G' /srv/team          # 3770
(umask 027 ; touch /tmp/f ; mkdir /tmp/d ; stat -c '%a %n' /tmp/f /tmp/d)
```

## Quiz

<details><summary>1. What is 754 in rwx form?</summary>

`rwxr-xr--`
</details>

<details><summary>2. A file is read-only and owned by root, inside a directory you own. Can you delete it?</summary>

Yes. Deleting changes the directory, and you have write and execute there. `rm` may ask for confirmation first.
</details>

<details><summary>3. How can a normal user change their password when they cannot write /etc/shadow?</summary>

`/usr/bin/passwd` has SUID and is owned by root, so it runs as root. The program itself makes sure you change only your own password.
</details>

<details><summary>4. How do you set up a folder where a team shares files?</summary>

`chgrp devs dir`, then `chmod 2770 dir`. SGID gives new files the group. Use umask 002 or 007 so members can edit each other's files. Add the sticky bit if they should not delete each other's.
</details>

<details><summary>5. A web server returns 403 for a file with mode 644. Why?</summary>

Often a parent directory lacks `x` for the web server's user. Check with `namei -l`. SELinux or AppArmor and the server's own config are the next suspects.
</details>

<details><summary>6. What modes result from umask 077?</summary>

Files 600, directories 700.
</details>

---

[Previous: Users and groups](05-users-and-groups.md) · [Home](README.md) · [Next: Packages](07-packages.md)

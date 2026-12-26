# Users and groups

## Recall

- The kernel knows users by number. UID 0 is root, whatever its name. Normal users usually start at 1000.
- Each user has one primary group (owns their new files) and any number of supplementary groups.

| File | Holds |
|---|---|
| `/etc/passwd` | Accounts, readable by everyone, no passwords |
| `/etc/shadow` | Password hashes and expiry, restricted |
| `/etc/group` | Groups and members |
| `/etc/gshadow` | Group passwords and admins |
| `/etc/sudoers` | Who may use sudo, edit only with `visudo` |

A line in `/etc/passwd`:

```text
asha:x:1001:1001:Asha K:/home/asha:/bin/bash
name:password in shadow:UID:GID:comment:home:shell
```

## Commands

```bash
# create
useradd -m -s /bin/bash asha     # -m makes the home directory
adduser asha                     # Debian/Ubuntu: interactive and friendlier
passwd asha                      # set password

# change
usermod -aG docker asha          # ADD to a group
usermod -g devs asha             # change primary group
usermod -s /bin/zsh asha         # change shell
usermod -l newname oldname       # rename login (home folder keeps its name)
usermod -d /new/home -m asha     # move home directory

# lock and expire
passwd -l asha                   # lock password
passwd -u asha                   # unlock
chage -M 90 asha                 # password expires every 90 days
chage -l asha                    # show expiry details

# groups
groupadd devs
gpasswd -d asha devs             # remove from a group

# inspect
id asha
getent passwd asha
who                              # logged in now

# delete
userdel asha                     # keeps home
userdel -r asha                  # deletes home and mail
```

To give someone sudo, add them to `sudo` (Debian/Ubuntu) or `wheel` (RHEL). To allow one command only, run `visudo` and add:

```text
asha ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

`su - asha` switches user with a full login environment. `sudo -l` lists what you may run.

## Gotchas

- **`usermod -G` without `-a` replaces all supplementary groups.** You can remove yourself from `sudo` this way. Always use `-aG`.
- New group membership applies at the next login. `newgrp docker` applies it in the current shell.
- Whether plain `useradd` creates a home directory depends on the distro: Ubuntu no, RHEL yes. Always pass `-m`.
- `passwd -l` blocks only the password. SSH keys can still work. To disable an account: `usermod -L -e 1 asha`.
- Never edit `/etc/sudoers` directly. A syntax error can lock everyone out of sudo. `visudo` checks it first.
- Being in the `docker` group is effectively root access.

## Lab

```bash
groupadd devs
useradd -m -s /bin/bash asha
usermod -aG devs asha
id asha
getent passwd asha
grep '^asha' /etc/shadow      # ! means no usable password yet
chage -M 90 asha && chage -l asha
usermod -G users asha         # the classic mistake: no -a
id asha                       # devs is gone
userdel -r asha
```

## Quiz

<details><summary>1. How do you add a user to a group without losing the others?</summary>

`usermod -aG group user`. Without `-a`, the list is replaced.
</details>

<details><summary>2. Why are password hashes in /etc/shadow and not /etc/passwd?</summary>

`/etc/passwd` must be readable by everyone so programs can map UIDs to names. Hashes there could be copied and cracked, so they live in a restricted file.
</details>

<details><summary>3. You added yourself to docker but still get "permission denied". Why?</summary>

Groups are read at login. Log out and back in, or run `newgrp docker`.
</details>

<details><summary>4. How do you create an account for a service that nobody can log in to?</summary>

`useradd -r -s /usr/sbin/nologin myservice`. `-r` makes it a system account.
</details>

<details><summary>5. An employee left. You ran passwd -l. Are you done?</summary>

No. SSH keys, running sessions and cron jobs remain. Expire the account with `usermod -L -e 1 <user>`, end their sessions, and remove their keys and cron jobs.
</details>

---

[Previous: Folder structure](03-folder-structure.md) · [Home](README.md) · [Next: Files](05-files.md)

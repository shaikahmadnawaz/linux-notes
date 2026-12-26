# Folder structure

## Recall

Everything hangs off one root, `/`. There are no drive letters: other disks are mounted into a folder.

| Path | Holds |
|---|---|
| `/etc` | System-wide config files |
| `/var` | Data that grows: logs, caches, databases |
| `/home` | Users' home directories |
| `/root` | The root user's home (not the same as `/`) |
| `/usr` | Installed programs and libraries, managed by the package manager |
| `/usr/local` | Software you built or installed by hand |
| `/opt` | Self-contained third-party apps |
| `/srv` | Data this machine serves, often unused |
| `/tmp` | Temporary files, anyone can write |
| `/boot` | Kernel and bootloader |
| `/dev` | Devices as files: `/dev/sda`, `/dev/null` |
| `/proc` | Live process and kernel info (virtual, not on disk) |
| `/sys` | Live device and driver info (virtual) |
| `/run` | Runtime data since boot: PIDs, sockets (in memory) |
| `/mnt`, `/media` | Manual mounts, removable media |

On most modern distros `/bin`, `/sbin` and `/lib` are symlinks into `/usr`.

An absolute path starts with `/`. A relative path starts from the directory you are in. `.` is here, `..` is the parent, `~` is your home.

## Commands

```bash
ls -l /                  # see the symlinks
ls -ld /tmp              # the directory itself, not its contents
cat /proc/cpuinfo        # CPU details
cat /proc/meminfo        # memory details
readlink -f /bin/sh      # where a link really ends
man hier                 # description of the layout
```

## Gotchas

- When a disk fills up, look in `/var` first. It is often `/var/log` or `/var/lib/docker`.
- Most files in `/proc` show size 0 but have content. The kernel generates it when you read.
- `/tmp` cleanup depends on the distro. Some clear it at boot, some by age. Never rely on files surviving there, or on them being deleted.
- Do not hand-edit files under `/usr` (except `/usr/local`). The next package update can overwrite them.

## Lab

```bash
ls -ld /bin /sbin /lib
ls -l /proc/version && cat /proc/version
readlink -f /bin/sh
echo "gone" > /dev/null
du -xsh /usr /var /etc
```

## Quiz

<details><summary>1. Where would you look for nginx config, nginx logs and the nginx binary?</summary>

`/etc/nginx`, `/var/log/nginx`, `/usr/sbin/nginx`.
</details>

<details><summary>2. What is the difference between / and /root?</summary>

`/` is the top of the filesystem. `/root` is the root user's home directory.
</details>

<details><summary>3. What is special about /proc?</summary>

It is a virtual filesystem. Nothing is on disk, the kernel produces the content when you read it. `/proc/<PID>/` describes one process.
</details>

<details><summary>4. What is /dev/null for?</summary>

It throws away whatever is written to it, for example `command > /dev/null 2>&1` to silence output.
</details>

<details><summary>5. What is the difference between /opt and /usr/local?</summary>

`/opt` is for self-contained third-party apps, each in its own folder. `/usr/local` is for software you install by hand into the usual `bin`, `lib` and `share` layout.
</details>

---

[Previous: Packages](02-packages.md) · [Home](README.md) · [Next: Users and groups](04-users-and-groups.md)

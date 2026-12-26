# Linux cheatsheet

Each heading links to the full notes.

### [System](01-fundamentals.md) and [packages](07-packages.md)

```bash
uname -r ; cat /etc/os-release    # kernel ; distro
apt update                        # refresh list
apt upgrade                       # install newer versions
apt install X ; apt purge X
dpkg -S /path                     # which package owns this file
```

### [Folders](02-folder-structure.md)

`/etc` config · `/var` logs and data · `/usr` programs · `/opt` third-party · `/proc` live kernel info · `/dev` devices · `/tmp` temporary

### [Files](03-files.md)

```bash
grep -rin "text" dir
find / -xdev -type f -size +100M
tail -F app.log
cmd > all.txt 2>&1
tar -czf out.tar.gz dir ; tar -xzf out.tar.gz
```

### [Vi](04-vi.md)

`i` type · `Esc` stop · `:wq` save and quit · `:q!` abandon · `dd` cut · `yy` copy · `p` paste · `u` undo · `/text` find · `:%s/a/b/g` replace all

### [Users](05-users-and-groups.md)

```bash
useradd -m -s /bin/bash asha ; passwd asha
usermod -aG sudo asha             # never forget the -a
id asha
visudo                            # the safe way to edit sudoers
```

### [Permissions](06-permissions.md)

`r=4 w=2 x=1` · 600 secrets · 644 files · 755 programs · 2770 shared folder

```bash
chmod 640 f ; chown user:group f
namei -l /path/to/file            # where does access break?
```

Deleting needs write on the directory. SUID runs as owner, SGID inherits the group, sticky stops others deleting your files.

### [Processes](08-processes.md)

```bash
ps aux --sort=-%cpu | head
pgrep -af name
kill PID                          # only if it will not stop: kill -9 PID
systemctl enable --now nginx
journalctl -u nginx -e
```

Exit 137 = SIGKILL (often out of memory) · 143 = SIGTERM

### [Slow server](09-monitoring.md)

```bash
uptime ; nproc                    # load against cores
free -h                           # read "available"
df -h ; df -i                     # space ; inodes
iostat -xz 1                      # disk I/O
journalctl -p err -b              # errors since boot
```

### [New disk](10-disks-and-storage.md)

```bash
lsblk -f                          # check the name twice
fdisk /dev/sdb                    # then: mkfs.ext4 /dev/sdb1
blkid                             # put the UUID in /etc/fstab
mkdir -p /data ; mount -a         # test before rebooting
lvextend -r -L +5G /dev/vg/lv     # grow LVM and its filesystem
```

### [Network down](11-networking.md)

```bash
ip a                              # have an IP?
ip r                              # have a route?
ping -c 3 1.1.1.1                 # reach the internet?
dig +short example.com            # DNS?
nc -zv host 443                   # port?
curl -v https://host              # app?
ss -tulnp                         # what is listening here
```

Refused = usually nothing listening · Timed out = usually a firewall or wrong IP

---

[Home](README.md)

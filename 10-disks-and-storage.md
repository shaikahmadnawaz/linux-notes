# Disks and storage

## Recall

A new disk takes four steps. The last one makes it survive a reboot:

```mermaid
flowchart LR
    P["Partition<br>fdisk"] --> F["Format<br>mkfs.ext4"] --> M["Mount<br>mount"] --> S["Keep it<br>/etc/fstab"]
```

LVM adds a flexible layer, so you can grow storage later without repartitioning:

```mermaid
flowchart LR
    D1[Disk 1] --> PV1[Physical volume] --> VG[Volume group, the pool]
    D2[Disk 2] --> PV2[Physical volume] --> VG
    VG --> LV1[Logical volume] --> FS1[Filesystem]
    VG --> LV2[Logical volume] --> FS2[Filesystem]
```

- Names: `/dev/sda` is a disk, `/dev/sda1` its first partition. NVMe: `/dev/nvme0n1` and `/dev/nvme0n1p1`.
- ext4 can grow and shrink. XFS (RHEL default) can grow, but do not plan on shrinking it.
- Swap is disk space used when RAM runs short. It is much slower than RAM.

## Commands

```bash
# look first, always
lsblk -f                          # disks, filesystems, UUIDs, mounts
blkid                             # UUIDs
fdisk -l                          # partition tables
df -hT                            # space and filesystem type

# new disk
fdisk /dev/sdb                    # g new GPT table, n new partition, p print, w write, q quit without saving
mkfs.ext4 /dev/sdb1               # or mkfs.xfs
mkdir -p /data
mount /dev/sdb1 /data
umount /data
mount -o remount,rw /data         # change options without unmounting

# LVM
pvcreate /dev/sdb
vgcreate data_vg /dev/sdb
lvcreate -L 10G -n app_lv data_vg
mkfs.ext4 /dev/data_vg/app_lv
pvs ; vgs ; lvs                   # inspect

# grow it later
vgextend data_vg /dev/sdc         # add a disk to the pool
lvextend -r -L +5G /dev/data_vg/app_lv    # -r grows the filesystem too

# swap file
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
swapon --show
swapoff /swapfile
mkswap /dev/sdb2 ; swapon /dev/sdb2    # or use a whole partition
```

An `/etc/fstab` line:

```text
UUID=1234-abcd  /data  ext4  defaults,nofail  0     2
what            where  type  options          dump  fsck order
```

Test it before rebooting: `findmnt --verify`, then `mount -a`.

## Gotchas

- **`mkfs` and `fdisk` can destroy data.** Run `lsblk` and read the device name twice.
- A bad `fstab` line can stop the machine booting. Run `mount -a` first, and use `nofail` for data disks.
- Use UUIDs in fstab. `/dev/sdb` can become `/dev/sdc` after a reboot.
- "Target is busy" on umount: `fuser -vm /data` shows who is using it. Often it is your own shell sitting inside.
- Mounting over a folder with files hides those files until you unmount. It does not delete them.
- Growing a cloud disk takes three steps: grow the volume in the console, grow the partition (`growpart /dev/sda 1`), grow the filesystem (`resize2fs` for ext4, `xfs_growfs` for XFS).

## Lab

This lab uses a file as a fake disk. Mounting needs a container with extra rights:

```bash
docker run -it --rm --privileged ubuntu:24.04 bash
```

`--privileged` also exposes the real disks of the machine running Docker, so stick to the commands below.

```bash
truncate -s 200M /tmp/disk.img
mkfs.ext4 -q /tmp/disk.img
mkdir -p /data && mount -o loop /tmp/disk.img /data
df -hT /data
echo hello > /data/file
umount /data
ls -A /data                       # empty: the file lives on the disk, not in the folder
truncate -s 400M /tmp/disk.img    # "grow the cloud disk"
e2fsck -fp /tmp/disk.img
resize2fs /tmp/disk.img
mount -o loop /tmp/disk.img /data
df -hT /data ; cat /data/file     # bigger, data intact
umount /data
```

## Quiz

<details><summary>1. A new disk /dev/sdb is attached. How do you make it available at /data permanently?</summary>

`lsblk` to confirm the name, `fdisk /dev/sdb` to partition, `mkfs.ext4 /dev/sdb1`, `mkdir /data`, get the UUID from `blkid`, add an fstab line, then `mount -a` to mount and check it.
</details>

<details><summary>2. Why use LVM?</summary>

You can grow volumes while they are in use, combine several disks into one pool, and take snapshots.
</details>

<details><summary>3. You ran lvextend but df shows the old size. Why?</summary>

The volume grew, the filesystem did not. Run `resize2fs` (ext4) or `xfs_growfs` (XFS), or use `lvextend -r` next time.
</details>

<details><summary>4. What is the difference between df and du?</summary>

`df` asks the filesystem how full it is. `du` adds up the files it can see. They differ when deleted files are still open or a mount hides files.
</details>

<details><summary>5. Why must /swapfile be mode 600?</summary>

It holds pieces of memory, which can include passwords and keys. Other users must not be able to read it.
</details>

<details><summary>6. A server will not boot after you edited fstab. What do you do?</summary>

Use the emergency shell or rescue mode, run `mount -o remount,rw /`, fix or comment out the line, reboot. On a cloud VM without a console, attach its disk to another VM and edit it there.
</details>

---

[Previous: Monitoring](09-monitoring.md) · [Home](README.md) · [Next: Networking](11-networking.md)

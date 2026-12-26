# Monitoring

## Recall

"The server is slow" usually comes down to one of these. Check them in order:

| Resource | First command | Bad sign |
|---|---|---|
| CPU | `uptime`, `top` | Load well above the number of cores (`nproc`) |
| Memory | `free -h` | Low available, constant swapping |
| Disk space | `df -h`, `df -i` | 100% of space or of inodes |
| Disk I/O | `iostat -xz 1` | High `await` and `%util` |
| Network | `ss -s`, `ping` | Packet loss, piles of connections |

Then the logs: `journalctl -p err -b`.

- Load average = processes running or waiting, averaged over 1, 5 and 15 minutes. On Linux it includes processes stuck on disk. Compare it with `nproc`: load 4 is fine on 8 cores, a queue on 2.
- Memory: Linux uses spare RAM as disk cache and gives it back on demand. Look at `available`, not `free`.

## Commands

```bash
# CPU and memory
top                               # P sort by CPU, M by memory, 1 per core, k kill, q quit
htop                              # friendlier, needs installing
nproc
free -h
vmstat 1 5                        # every second, five times

# disk
df -h                             # space per filesystem
df -i                             # inodes per filesystem
du -xh --max-depth=1 / | sort -h  # what is using it
iostat -xz 1                      # package: sysstat

# logs
journalctl -f                     # follow everything
journalctl -u nginx --since "1 hour ago"
journalctl -p err -b              # errors since boot
tail -F /var/log/syslog           # Debian/Ubuntu (RHEL: /var/log/messages)
dmesg -T | tail                   # kernel messages
```

In `top`'s CPU line: `us` programs, `sy` kernel, `id` idle, `wa` waiting for disk, `st` time taken by other VMs on the host.

In `vmstat`: `r` above the core count means a CPU queue, `si`/`so` constantly above zero means swapping. Skip the first line, it is the average since boot.

## Gotchas

- Low `free` memory is normal. Worry when `available` is low.
- High load with idle CPU usually means waiting on disk. Look at `wa` and at processes in state `D`.
- "No space left on device" while `df -h` shows free space: you probably ran out of inodes (`df -i`), usually from huge numbers of tiny files.
- `df` says full but `du` cannot find it: a deleted file may still be held open. `lsof +L1` finds it, restarting that process frees it.
- In a container, `free` shows the host's memory, not the container's limit.
- Some installs have no `/var/log/syslog`. Use `journalctl`.

## Lab

```bash
nproc ; uptime ; free -h
vmstat 1 3
df -h / ; df -i /
du -xh --max-depth=1 /usr | sort -h | tail -5
yes > /dev/null &                          # burn one core
YES=$!
sleep 3 ; top -b -n 1 | head -12
kill $YES
```

## Quiz

<details><summary>1. Load average is 8.0. Is that bad?</summary>

It depends on cores. On 16 it is about half busy, on 2 there is a long queue. Compare the 1 and 15 minute values to see if it is rising.
</details>

<details><summary>2. free shows 200 MB free of 16 GB. Do you worry?</summary>

Not from that alone. Most may be cache. Check `available`, and whether the machine is actively swapping.
</details>

<details><summary>3. The disk is full. What do you do?</summary>

`df -h` to find which filesystem, then `du -xh --max-depth=1 <mount> | sort -h` and go down into the largest. Check `df -i`. If `du` does not add up, `lsof +L1`. Rotate or truncate logs rather than deleting ones in use.
</details>

<details><summary>4. A process vanished overnight. How do you check for the out-of-memory killer?</summary>

`journalctl -k | grep -i "out of memory"`, or `dmesg -T | grep -i oom`. Add `-b -1` to `journalctl` if the machine rebooted since.
</details>

<details><summary>5. What does high wa in top mean?</summary>

CPUs are idle because work is waiting on disk. Check `iostat -xz 1`, and `iotop` to find the process.
</details>

---

[Previous: Processes](08-processes.md) · [Home](README.md) · [Next: Disks and storage](10-disks-and-storage.md)

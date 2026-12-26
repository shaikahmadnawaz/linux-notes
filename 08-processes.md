# Processes

## Recall

- A process is a running program with a PID and a parent (PPID). PID 1 (systemd on most distros) starts the rest.
- A daemon is a process that runs in the background, such as nginx or sshd.
- You control a process by sending it signals.

| Signal | No. | Meaning | Can a program catch it? |
|---|---|---|---|
| SIGHUP | 1 | Terminal closed. Many daemons reload config on it | Yes |
| SIGINT | 2 | `Ctrl+C` | Yes |
| SIGKILL | 9 | Ended by the kernel, no cleanup | **No** |
| SIGTERM | 15 | Please exit. What `kill` sends by default | Yes |
| SIGCONT | 18 | Resume | Yes |
| SIGSTOP | 19 | Pause | **No** |
| SIGTSTP | 20 | `Ctrl+Z` | Yes |

| State in `ps` | Meaning |
|---|---|
| `R` | Running or ready to run |
| `S` | Sleeping, waiting for something |
| `D` | Uninterruptible wait, usually disk or network storage |
| `T` | Stopped |
| `Z` | Zombie: finished, but its parent has not collected the exit code |

Nice runs from -20 (highest priority) to 19 (lowest). Raising priority normally needs root.

## Commands

```bash
# find
ps aux                              # everything
ps -ef --forest                     # as a tree
ps aux --sort=-%mem | head          # top memory users
ps -u asha                          # one user's processes
ps -C nginx                         # by program name
pgrep -af nginx                     # PID and full command
pidof nginx

# signal
kill PID                            # SIGTERM, try this first
kill -9 PID                         # last resort
pkill nginx                         # by name
kill -STOP PID ; kill -CONT PID     # pause, resume

# priority
nice -n 10 ./backup.sh
renice -n 5 -p PID

# jobs in this shell
./long.sh &                         # start in background
jobs                                # list
fg %1                               # bring to foreground
bg %1                               # after Ctrl+Z, continue in background
nohup ./long.sh > out.log 2>&1 &    # survives logout

# services (systemd)
systemctl status nginx
systemctl list-units --type=service
systemctl start nginx               # now
systemctl enable nginx              # at boot
systemctl enable --now nginx        # both
systemctl reload nginx              # reread config without a restart, if supported
systemctl --failed
systemctl daemon-reload             # after editing a unit file
journalctl -u nginx -e              # its logs, jump to the end
```

## Gotchas

- Try plain `kill` before `kill -9`. After `-9` the process gets no chance to save data, remove lock files or stop its children.
- A service you only `start` is gone after a reboot, and one you only `enable` is not running yet. `enable --now` does both.
- You cannot kill a zombie because it is already dead. Fix or restart its parent.
- `pkill java` hits every matching process. Preview with `pgrep -af java`.
- `pkill` and `pgrep` match only the first 15 characters of the name. Use `-f` to match the full command line.

## Lab

```bash
sleep 500 &
PID=$!
ps -o pid,ppid,stat,ni,cmd -p $PID
kill -STOP $PID ; sleep 1 ; ps -o stat= -p $PID    # T
kill -CONT $PID ; sleep 1 ; ps -o stat= -p $PID    # S
renice -n 10 -p $PID
kill $PID ; wait $PID || echo "exit code $?"       # 143 = 128 + 15
```

## Quiz

<details><summary>1. What is the difference between kill and kill -9?</summary>

`kill` sends SIGTERM, which a program can catch to clean up. `-9` sends SIGKILL, which it cannot catch, so it ends without cleanup.
</details>

<details><summary>2. What is a zombie and how do you remove it?</summary>

A finished process whose parent has not read its exit status. It uses only a slot in the process table. Fix or restart the parent. When the parent exits, PID 1 cleans up.
</details>

<details><summary>3. A container exits with code 137. What happened?</summary>

137 = 128 + 9, so SIGKILL. Commonly the out-of-memory killer, or `docker stop` hitting its timeout. 143 would be SIGTERM.
</details>

<details><summary>4. What is the difference between systemctl start and enable?</summary>

`start` runs it now. `enable` makes it start at boot.
</details>

<details><summary>5. kill -9 does not get rid of a process. Why?</summary>

It is probably in state `D`, stuck in the kernel waiting on something like a dead NFS mount. Or it is a zombie. Or something such as systemd restarts it, in which case the PID changes.
</details>

<details><summary>6. How do you move a running foreground command to the background and keep it after logout?</summary>

`Ctrl+Z`, `bg`, then `disown -h %1`. Next time use `tmux` or `nohup`.
</details>

---

[Previous: Permissions](07-permissions.md) · [Home](README.md) · [Next: Monitoring](09-monitoring.md)

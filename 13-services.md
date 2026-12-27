# Services

## Recall

systemd starts and watches the services on most distros. A service is described by a unit file. [Processes](08-processes.md) has the commands to start and stop one. This page is about writing your own.

| Folder | Holds |
|---|---|
| `/usr/lib/systemd/system` | Units from packages. Do not edit them |
| `/etc/systemd/system` | Your units, and your changes to the others. These win |

A unit file for an app:

```text
[Unit]
Description=My app
Wants=network-online.target
After=network-online.target

[Service]
User=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp.env
ExecStart=/opt/myapp/bin/server --port 8080
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

| Line | Means |
|---|---|
| `After=` | The order only. It does not start the other unit |
| `Wants=` | Start the other unit too, but carry on if it fails |
| `Requires=` | Start it too, and do not run without it |
| `User=` | Who it runs as. Without this it is root |
| `EnvironmentFile=` | A file with `NAME=value` lines |
| `Restart=on-failure` | Start again after a crash, but not after a clean exit |
| `WantedBy=multi-user.target` | What `systemctl enable` hooks it to: normal boot |

`Type=` says when the service counts as started. The default, `simple`, is right for a program that stays in the foreground. Use `oneshot` for a script that does its job and ends.

## Commands

```bash
systemctl cat nginx                   # the unit file, with your changes
systemctl edit nginx                  # change a few lines without touching the original
systemctl edit --full nginx           # copy the whole file and edit that
systemctl daemon-reload               # after editing a file by hand
systemctl restart myapp               # needed for the change to take effect
systemd-analyze verify /etc/systemd/system/myapp.service     # check for mistakes

systemctl status myapp                # state, exit code, last log lines
systemctl is-active myapp             # for scripts
journalctl -u myapp -n 50 --no-pager  # last 50 lines
journalctl -u myapp -f                # follow
systemctl show myapp -p Restart,NRestarts,MainPID
systemctl reset-failed myapp          # clear "start request repeated too quickly"
systemctl mask myapp                  # make it impossible to start. unmask undoes it
```

`systemctl edit` makes a small file, `/etc/systemd/system/nginx.service.d/override.conf`, called a drop-in. Package updates do not overwrite it.

To run something on a schedule, use a systemd timer or cron. Both are in [shell-scripting-notes](https://github.com/shaikahmadnawaz/shell-scripting-notes/blob/main/10-automation.md).

## Gotchas

- Use the full path to the program in `ExecStart`, so that it does not depend on `PATH`.
- `ExecStart` is not a shell. `|`, `>`, `&&` and `~` do not work. Put them in a script, or use `/bin/bash -c '...'`.
- A service does not read your `.bashrc`. If it works by hand but not as a service, compare the user, the folder and the environment variables.
- Do not start the program in the background with `&` or a "daemon" option when `Type=simple`. systemd thinks it has ended.
- To replace `ExecStart` in a drop-in, write an empty `ExecStart=` line first and the new one after it.
- After five starts in ten seconds, systemd gives up with "start request repeated too quickly". Read the log for the real error.
- Exit code 203/EXEC means it could not run the program: wrong path, not executable, or a missing shebang. 217/USER means the user does not exist.

## Lab

A normal container has no systemd, so this one installs it and starts it as PID 1. `--privileged` gives the container almost full control of the host, so use it only for a lab like this.

```bash
docker run -d --name services --privileged ubuntu:24.04 bash -c "apt-get update && apt-get install -y systemd-sysv && exec /sbin/init"
docker logs -f services     # wait until the output stops, then press Ctrl+C
docker exec -it services bash
```

Inside it:

```bash
useradd -r -s /usr/sbin/nologin myapp
cat > /usr/local/bin/myapp <<'EOF'
#!/bin/bash
echo "started as $(whoami), COLOR=$COLOR"
while true; do sleep 5; done
EOF
chmod +x /usr/local/bin/myapp
echo COLOR=blue > /etc/myapp.env

cat > /etc/systemd/system/myapp.service <<'EOF'
[Unit]
Description=My app

[Service]
User=myapp
EnvironmentFile=/etc/myapp.env
ExecStart=/usr/local/bin/myapp
Restart=on-failure
RestartSec=1

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now myapp
sleep 1
systemctl status myapp --no-pager
journalctl -u myapp --no-pager                       # started as myapp, COLOR=blue

kill -9 "$(systemctl show myapp -p MainPID --value)" # a crash
sleep 3
systemctl is-active myapp                            # active, systemd started it again
systemctl show myapp -p NRestarts                    # 1

mkdir -p /etc/systemd/system/myapp.service.d         # what "systemctl edit" does
printf '[Service]\nEnvironment=COLOR=red\nExecStart=\nExecStart=/usr/local/bin/nope\n' > /etc/systemd/system/myapp.service.d/override.conf
systemctl daemon-reload && systemctl restart myapp
sleep 1
journalctl -u myapp --no-pager | grep EXEC | tail -2  # 203/EXEC, wrong path
rm /etc/systemd/system/myapp.service.d/override.conf
systemctl daemon-reload && systemctl reset-failed myapp ; systemctl restart myapp
systemctl is-active myapp
exit
```

Then remove it:

```bash
docker rm -f services
```

## Quiz

<details><summary>1. How do you run your own program as a service?</summary>

Write a unit file in `/etc/systemd/system` with `ExecStart`, `User` and `Restart`, run `systemctl daemon-reload`, then `systemctl enable --now name`.
</details>

<details><summary>2. A program works when you run it, but fails as a service. Why?</summary>

It runs as another user, in another folder and without your `.bashrc`. Look at `journalctl -u name`, then set `User`, `WorkingDirectory` and the variables in the unit.
</details>

<details><summary>3. What is the difference between After and Requires?</summary>

`After` only sets the order. `Requires` also starts the other unit, and this one does not start if that fails. You often need both.
</details>

<details><summary>4. How do you change a setting of a service that came from a package?</summary>

`systemctl edit name`, which writes a drop-in under `/etc`. A change in `/usr/lib` is lost at the next update.
</details>

<details><summary>5. You edited a unit file and nothing changed. What did you forget?</summary>

`systemctl daemon-reload` to read the file, and `systemctl restart` to start the service with it.
</details>

---

[Previous: SSH](12-ssh.md) · [Home](README.md) · [Cheatsheet](cheatsheet.md)

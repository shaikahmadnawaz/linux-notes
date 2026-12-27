# Fundamentals

## Recall

- Linux is only the kernel. A distribution such as Ubuntu adds system libraries, utilities and a package manager.
- Layers, top to bottom:

```mermaid
flowchart TB
    A["Applications: nginx, docker, vim"] --> L
    T["Shell and tools: bash, ls, grep, systemctl"] --> L
    L["Libraries: glibc, openssl"] -- system calls --> K
    K["Kernel: processes, memory, filesystems, network, drivers"] --> H
    H["Hardware: CPU, RAM, disk, network card"]
```

- The kernel controls the hardware. Programs ask it for things through system calls.
- The shell reads your command, finds the program and asks the kernel to run it. It is an ordinary program, which is why you can swap bash for zsh.
- Servers mostly run Linux because it is free, runs without a GUI, is easy to script and keeps users well separated. Most updates need no reboot, though a kernel update normally does.

| Distro | Remember it as |
|---|---|
| Debian | Very stable, the base of Ubuntu |
| Ubuntu | Beginner friendly, common on cloud servers |
| RHEL | Paid enterprise support |
| Rocky / AlmaLinux | Free RHEL-compatible, took over from CentOS Linux |
| Fedora | Newer features first, feeds into RHEL |
| Arch | Rolling release, build it yourself |
| Alpine | Tiny, popular for container images |
| Kali | Security testing |

### Environment variables

A variable you set belongs to your shell. `export` puts it in the environment, and every program started from there gets a copy. A program cannot change the environment of the shell that started it.

`PATH` is the list of folders where the shell looks for commands. The first match wins.

| File | Read by | Put here |
|---|---|---|
| `~/.bashrc` | Each new interactive Bash that is not a login shell | Aliases, prompt |
| `~/.profile` or `~/.bash_profile` | Login shells, such as SSH. Usually also loads `.bashrc` | `PATH` and exports |
| `/etc/profile.d/*.sh` | Login shells of every user | Exports for everyone |
| `/etc/environment` | Every login. Plain `NAME=value` lines, not a script | Settings for the whole machine |

## Commands

```bash
uname -r              # kernel version
cat /etc/os-release   # distro and version
echo $SHELL           # your login shell
cat /etc/shells       # shells installed
uptime                # how long it has been running, plus load
man ls                # manual page
type cd               # builtin, alias or program?

env                             # everything in the environment
echo "$PATH"
export EDITOR=vim               # for this shell and what it starts
EDITOR=nano visudo              # for one command only
export PATH="$PATH:/opt/app/bin"     # add a folder, keep the rest
unset EDITOR
source ~/.bashrc                # read the file again in this shell
```

## Gotchas

- `uname` shows the kernel, not the distro. Use `/etc/os-release` for the distro.
- A container shares the host's kernel. An Ubuntu container on a Fedora host reports Fedora's kernel version.
- `export` lasts until you close the shell. Put it in a file from the table to keep it.
- Cron jobs and systemd services do not read `.bashrc`. "Works by hand, fails in cron" is usually a short `PATH`.
- `PATH=/opt/app/bin` without `$PATH` makes `ls` and everything else "command not found". Open a new shell, or type `/usr/bin/ls`.
- `sudo` drops most of your variables. Pass one with `sudo NAME=value command`.
- Alpine uses `musl` instead of `glibc`, so some prebuilt binaries fail on it.
- Mounting `/var/run/docker.sock` into a container gives it control of Docker, which is effectively root on the host. Do it only when needed.

## Lab

```bash
uname -r
grep PRETTY_NAME /etc/os-release
cat /etc/shells
type cd ls

color=blue
bash -c 'echo "child sees: $color"'       # empty, it was not exported
export color
bash -c 'echo "child sees: $color"'       # blue

mkdir -p /opt/app/bin
printf '#!/bin/bash\necho hello from my tool\n' > /opt/app/bin/mytool
chmod +x /opt/app/bin/mytool
mytool                                    # command not found
export PATH="$PATH:/opt/app/bin"
mytool ; type mytool
```

Run `uname -r` in a second container from another distro (`docker run --rm alpine uname -r`). Both print the same version, because both use the host's kernel.

## Quiz

<details><summary>1. What is the difference between Linux and Ubuntu?</summary>

Linux is the kernel. Ubuntu is a distribution: that kernel plus libraries, tools, a package manager and defaults.
</details>

<details><summary>2. How does a program read a file if it does not control the disk?</summary>

It makes system calls (`open`, `read`). The kernel checks permissions, talks to the disk through a driver and returns the data.
</details>

<details><summary>3. Is the shell part of the kernel?</summary>

No. It is a normal user program that starts other programs through system calls.
</details>

<details><summary>4. How does a container differ from a VM?</summary>

A container shares the host's kernel and brings only its own files and tools. A VM boots its own kernel.
</details>

<details><summary>5. Which commands show the distro version and the kernel version?</summary>

`cat /etc/os-release` and `uname -r`.
</details>

<details><summary>6. What does export do?</summary>

It puts a variable in the environment, so programs started from this shell get it too. Without it only the shell itself sees the variable.
</details>

<details><summary>7. A script works in your terminal but cron says "command not found". Why?</summary>

Cron does not load your `.bashrc` or `.profile`, so its `PATH` is short. Use full paths or set `PATH` at the top of the script.
</details>

---

[Home](README.md) · [Next: Folder structure](02-folder-structure.md)

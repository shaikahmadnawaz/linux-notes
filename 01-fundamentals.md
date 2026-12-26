# Fundamentals

## Recall

- Linux is only the kernel. A distribution such as Ubuntu adds system libraries, utilities and a package manager.
- Layers, top to bottom:

```text
Applications     nginx, docker, vim
Shell and tools  bash, ls, grep, systemctl
Libraries        glibc, openssl
---------------- system calls ----------------
Kernel           processes, memory, filesystems, network, drivers
Hardware         CPU, RAM, disk, network card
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

The kernel source is at [git.kernel.org](https://git.kernel.org/), with a mirror on [GitHub](https://github.com/torvalds/linux).

## Commands

```bash
uname -r              # kernel version
cat /etc/os-release   # distro and version
echo $SHELL           # your login shell
cat /etc/shells       # shells installed
uptime                # how long it has been running, plus load
man ls                # manual page
type cd               # builtin, alias or program?
```

## Gotchas

- `uname` shows the kernel, not the distro. Use `/etc/os-release` for the distro.
- A container shares the host's kernel. An Ubuntu container on a Fedora host reports Fedora's kernel version.
- Alpine uses `musl` instead of `glibc`, so some prebuilt binaries fail on it.
- Mounting `/var/run/docker.sock` into a container gives it control of Docker, which is effectively root on the host. Do it only when needed.

## Lab

```bash
uname -r
grep PRETTY_NAME /etc/os-release
cat /etc/shells
type cd ls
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

---

[Home](README.md) · [Next: Packages](02-packages.md)

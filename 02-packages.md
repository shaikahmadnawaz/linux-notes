# Packages

## Recall

- A package manager installs, updates and removes software, and works out dependencies for you.
- Packages come from repositories: servers listed in a config file and trusted through signing keys.
- `update` refreshes the list of packages. `upgrade` installs the newer versions.

## Commands

| Task | Debian / Ubuntu | RHEL / Fedora | Arch | openSUSE |
|---|---|---|---|---|
| Refresh list | `apt update` | `dnf check-update` | part of `-Syu` | `zypper refresh` |
| Upgrade all | `apt upgrade` | `dnf upgrade` | `pacman -Syu` | `zypper update` |
| Install | `apt install nginx` | `dnf install nginx` | `pacman -S nginx` | `zypper install nginx` |
| Remove | `apt remove nginx` | `dnf remove nginx` | `pacman -R nginx` | `zypper remove nginx` |
| Search | `apt search nginx` | `dnf search nginx` | `pacman -Ss nginx` | `zypper search nginx` |

More for apt:

```bash
apt purge nginx         # remove, and delete its system config too
apt autoremove          # drop dependencies nothing needs any more
apt show nginx          # version, size, dependencies
apt list --installed
dpkg -L bash            # files a package installed
dpkg -S /etc/bash.bashrc   # which package owns this file
apt-mark hold nginx     # keep this version during upgrades
```

For automatic security updates on Ubuntu, install `unattended-upgrades` and run `dpkg-reconfigure unattended-upgrades`.

Repository config: `/etc/apt/sources.list` and `/etc/apt/sources.list.d/` (Ubuntu 24.04 uses `ubuntu.sources` there), `/etc/yum.repos.d/` on RHEL.

## Gotchas

- "Unable to locate package" often means you have not run `apt update`. Fresh containers ship with an empty list.
- `apt remove` leaves config files behind. `purge` removes them.
- `dnf check-update` exits with code 100 when updates exist. That is not an error, but it can fail a script.
- In scripts and Dockerfiles use `apt-get install -y`. The `apt` command is meant for people and its output may change.
- On a production server, leave off the `-y` when you upgrade and read the list of changes first.

## Lab

```bash
apt-get update
apt-get install -y tree
dpkg -L tree | head
dpkg -S "$(which tree)"
apt-get purge -y tree
```

## Quiz

<details><summary>1. What is the difference between apt update and apt upgrade?</summary>

`update` downloads the latest package lists and installs nothing. `upgrade` installs newer versions using those lists.
</details>

<details><summary>2. What is the difference between remove and purge?</summary>

`remove` keeps the package's config files, `purge` deletes them. Neither touches files in your home directory.
</details>

<details><summary>3. How do you find which package owns a file?</summary>

`dpkg -S /path` on Debian/Ubuntu, `rpm -qf /path` on RHEL.
</details>

<details><summary>4. Why do Dockerfiles join apt-get update and install in one RUN?</summary>

Each RUN is a cached layer. If they are separate, a stale cached list can be used with a new install line, which then fails or installs old versions.
</details>

<details><summary>5. How do you stop one package from being upgraded?</summary>

`apt-mark hold <package>`, and `apt-mark unhold <package>` to undo it.
</details>

---

[Previous: Fundamentals](01-fundamentals.md) · [Home](README.md) · [Next: Folder structure](03-folder-structure.md)

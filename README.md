# Linux Notes

Linux notes for people who are learning it, or who learned it once and need it back before an interview or an on-call shift.

Each topic starts with a short summary, then the commands, the mistakes people usually make, a lab you can paste into a container, and a quiz with the answers hidden.

## How to revise

If you are new to Linux, go through 01 to 11 in order and run every lab.

If you already know it, start with the quizzes and read the notes only for the questions you got wrong. Say your answer out loud before you open the real one, because it is easy to think you knew it once you have seen it.

The night before an interview, read the gotchas and quizzes. With five minutes left, read the [cheatsheet](cheatsheet.md).

## Topics

| # | Topic | Covers |
|---|---|---|
| 01 | [Fundamentals](01-fundamentals.md) | Kernel, shell, distros, why servers run Linux |
| 02 | [Packages](02-packages.md) | apt, dnf, pacman, zypper, repositories |
| 03 | [Folder structure](03-folder-structure.md) | What lives in `/etc`, `/var`, `/proc` and the rest |
| 04 | [Users and groups](04-users-and-groups.md) | useradd, passwd, usermod, sudo |
| 05 | [Files](05-files.md) | Create, copy, view, redirect, find, grep |
| 06 | [Vi editor](06-vi.md) | Modes, movement, editing, search and replace |
| 07 | [Permissions](07-permissions.md) | chmod, chown, umask, SUID, SGID, sticky bit |
| 08 | [Processes](08-processes.md) | ps, signals, jobs, nice, systemctl |
| 09 | [Monitoring](09-monitoring.md) | CPU, memory, disk, logs |
| 10 | [Networking](10-networking.md) | ip, ss, DNS, curl, troubleshooting order |
| 11 | [Disks and storage](11-disks-and-storage.md) | Partition, format, mount, fstab, LVM, swap |

## Lab machine

You need [Docker](https://docs.docker.com/get-started/get-docker/) on Windows, macOS or Linux. The labs run as root in an Ubuntu container that is deleted when you type `exit`. Start a new one for each lab:

```bash
docker run -it --rm ubuntu:24.04 bash
```

If you want one machine that keeps your work between sessions, create it once and go back in whenever you like. Files in `/data` survive even if you delete the container:

```bash
docker run -dit --name linux-box --hostname linux-box -v linux-data:/data ubuntu:24.04
docker exec -it linux-box bash    # open a shell in it
docker start linux-box            # if it was stopped
```

Lab 11 needs an extra flag, which is given on that page. `systemctl` and `journalctl` do not work in a plain container, so practise those in WSL2 or a VM.

## Contributing

Found a mistake or have a better quiz question? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credit

The topic list comes from [iam-veeramalla/ultimate-linux-guide](https://github.com/iam-veeramalla/ultimate-linux-guide), the notes for Abhishek Veeramalla's YouTube course. The text, labs and quizzes in this repo are not copied from it.

## License

[MIT](LICENSE)

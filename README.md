# Linux Notes

Linux notes for people who are learning it, or who learned it once and need it back before an interview or an on-call shift.

Each topic starts with a short summary, then the commands, the mistakes people usually make, a lab you can paste into a container, and a quiz with the answers hidden.

## How to revise

If you are new to Linux, go through 01 to 13 in order and run every lab.

If you already know it, start with the quizzes and read the notes only for the questions you got wrong. Say your answer out loud before you open the real one, because it is easy to think you knew it once you have seen it.

The night before an interview, read the gotchas and quizzes. With five minutes left, read the [cheatsheet](cheatsheet.md).

## Topics

| # | Topic | Covers |
|---|---|---|
| 01 | [Fundamentals](01-fundamentals.md) | Kernel, shell, distros, environment variables |
| 02 | [Folder structure](02-folder-structure.md) | What lives in `/etc`, `/var`, `/proc` and the rest |
| 03 | [Files](03-files.md) | Create, copy, view, redirect, find, grep |
| 04 | [Vi editor](04-vi.md) | Modes, movement, editing, search and replace |
| 05 | [Users and groups](05-users-and-groups.md) | useradd, passwd, usermod, sudo |
| 06 | [Permissions](06-permissions.md) | chmod, chown, umask, SUID, SGID, sticky bit |
| 07 | [Packages](07-packages.md) | apt, dnf, pacman, zypper, repositories |
| 08 | [Processes](08-processes.md) | ps, signals, jobs, limits, systemctl |
| 09 | [Monitoring](09-monitoring.md) | CPU, memory, disk, logs |
| 10 | [Disks and storage](10-disks-and-storage.md) | Partition, format, mount, fstab, LVM, swap |
| 11 | [Networking](11-networking.md) | ip, ss, DNS, curl, troubleshooting order |
| 12 | [SSH](12-ssh.md) | Keys, config file, jump hosts, safer servers |
| 13 | [Services](13-services.md) | Writing systemd units, restarts, drop-ins |

Once you are comfortable with the commands, go on to [shell-scripting-notes](https://github.com/shaikahmadnawaz/shell-scripting-notes). For containers, see [docker-notes](https://github.com/shaikahmadnawaz/docker-notes).

## Lab machine

You need [Docker](https://docs.docker.com/get-started/get-docker/) on Windows, macOS or Linux. The labs run as root in an Ubuntu container that is deleted when you type `exit`. Start a new one for each lab:

```bash
docker run -it --rm ubuntu:24.04 bash
```

Labs 10 and 13 start differently, and each page tells you how. `systemctl` and `journalctl` do not work in a plain container. Lab 13 sets one up where they do.

## Contributing

Found a mistake or have a better quiz question? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credit

Most of the topic list comes from [iam-veeramalla/ultimate-linux-guide](https://github.com/iam-veeramalla/ultimate-linux-guide), the notes for Abhishek Veeramalla's YouTube course. The text, labs and quizzes in this repo are not copied from it.

## License

[MIT](LICENSE)

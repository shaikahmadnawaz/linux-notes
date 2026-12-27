# SSH

## Recall

SSH gives you an encrypted shell on another machine. Two checks happen when you connect:

1. The server proves who it is with its host key. Your machine remembers that key in `~/.ssh/known_hosts` and warns you if it changes.
2. You prove who you are, with a password or, better, with a key pair.

A key pair is two files. The private key stays on your machine. The public key (`.pub`) can go anywhere, and each server you use has a copy of it. The private key itself is never sent.

| File | Where | Holds |
|---|---|---|
| `~/.ssh/id_ed25519` | Your machine | Private key |
| `~/.ssh/id_ed25519.pub` | Your machine | Public key |
| `~/.ssh/config` | Your machine | Short names and settings for servers |
| `~/.ssh/known_hosts` | Your machine | Host keys of servers you have connected to |
| `~/.ssh/authorized_keys` | The server | Public keys that may log in as this user |
| `/etc/ssh/sshd_config` | The server | Settings of the SSH server |

The server ignores your key if others could have changed it, so the modes matter: 700 for `~/.ssh`, 600 for private keys and `authorized_keys`.

## Commands

```bash
# keys
ssh-keygen -t ed25519 -C "asha laptop"       # make a pair. Give it a passphrase
ssh-copy-id asha@server                      # add your public key to the server
eval "$(ssh-agent)" && ssh-add               # type the passphrase once per session
ssh-keygen -lf ~/.ssh/id_ed25519.pub         # fingerprint of a key

# connect
ssh asha@server
ssh -p 2222 -i ~/.ssh/work asha@server       # other port, other key
ssh asha@server 'df -h'                      # run one command and come back
ssh -J asha@bastion asha@10.0.1.5            # through a jump host
ssh -v asha@server                           # show every step, for debugging

# copy files
scp app.conf asha@server:/tmp/
rsync -av site/ asha@server:/var/www/site/   # sends only what changed

# server side
sshd -t                                      # check the config for mistakes
sshd -T | grep -i passwordauth               # the value really in use
systemctl reload ssh                         # sshd on RHEL
journalctl -u ssh -e                         # why a login was refused
```

With this in `~/.ssh/config`, `ssh web` is enough, and `scp` and `rsync` know the name too:

```text
Host web
    HostName 203.0.113.10
    User asha
    IdentityFile ~/.ssh/work

Host 10.0.1.*
    User asha
    ProxyJump bastion.example.com
```

Safer settings for a server, in `/etc/ssh/sshd_config.d/00-hardening.conf`:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

For port forwarding, see [VPN and tunneling](https://github.com/shaikahmadnawaz/networking-notes/blob/main/09-vpn-and-tunneling.md) in networking-notes.

## Gotchas

- **Before you turn off passwords, log in with your key.** Then keep that session open and test a new login in a second window.
- In `sshd_config` the first value found wins, not the last. On Ubuntu the files in `sshd_config.d` are read first, and cloud images often have one there that turns passwords on. Check with `sshd -T`.
- "Permission denied (publickey)": wrong user, wrong key, the public key is not on the server, or the modes are too open. `ssh -v` shows which keys were tried.
- "UNPROTECTED PRIVATE KEY FILE" means others can read your key. Run `chmod 600` on it.
- "REMOTE HOST IDENTIFICATION HAS CHANGED" is normal if the server was rebuilt. If it was not, somebody may be in between, so find out first. `ssh-keygen -R server` removes the old key.
- Ubuntu 24.04 starts SSH through `ssh.socket`. After changing `Port`, run `systemctl daemon-reload` and `systemctl restart ssh.socket`.
- `ssh` inside a `while read` loop swallows the rest of the list, so only the first server is done. Use `ssh -n`.
- Never copy a private key to a server so that you can hop to the next one. Use `ssh -J`.

## Lab

This runs an SSH server and connects to it from the same container.

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y openssh-server < /dev/null
mkdir -p /run/sshd && /usr/sbin/sshd
useradd -m -s /bin/bash asha

ssh-keygen -q -t ed25519 -N "" -f ~/.ssh/lab          # no passphrase, only for this lab
ls -l ~/.ssh
install -d -m 700 -o asha -g asha /home/asha/.ssh     # what ssh-copy-id does for you
install -m 600 -o asha -g asha ~/.ssh/lab.pub /home/asha/.ssh/authorized_keys

cat > ~/.ssh/config <<'EOF'
Host lab
    HostName 127.0.0.1
    User asha
    IdentityFile ~/.ssh/lab
    StrictHostKeyChecking accept-new
EOF
ssh -n lab 'whoami; hostname'                         # asha. -n: do not read the lines you pasted
cat ~/.ssh/known_hosts | cut -c1-60

chmod 777 /home/asha/.ssh                             # too open
ssh -n -o BatchMode=yes lab whoami                    # Permission denied
chmod 700 /home/asha/.ssh
ssh -n lab whoami                                     # works again

sshd -T | grep -E '^(passwordauthentication|permitrootlogin)'
printf 'PermitRootLogin no\nPasswordAuthentication no\n' > /etc/ssh/sshd_config.d/00-hardening.conf
sshd -t && kill -HUP "$(cat /run/sshd.pid)"           # check, then reload
sshd -T | grep -E '^(passwordauthentication|permitrootlogin)'
ssh -n lab 'echo still in'
```

## Quiz

<details><summary>1. How does logging in with a key work?</summary>

The server has your public key. Your machine signs a piece of data from the session with the private key, and the server checks the signature with the public one. The private key never leaves your machine.
</details>

<details><summary>2. You get "Permission denied (publickey)". What do you check?</summary>

The user name, which key was offered (`ssh -v`), that the public key is in that user's `authorized_keys`, and the modes of the home folder, `.ssh` and `authorized_keys`. The server's log gives the exact reason.
</details>

<details><summary>3. How do you make SSH on a new server safer?</summary>

Use keys only, turn off password and root login, allow port 22 only from known addresses or through a bastion, and install updates. Changing the port only reduces noise in the logs.
</details>

<details><summary>4. How do you reach a server that has no public IP?</summary>

Through a machine that does: `ssh -J user@bastion user@private-ip`, or with `ProxyJump` in `~/.ssh/config`. A VPN also works.
</details>

<details><summary>5. A colleague leaves the team. What do you do about SSH?</summary>

Remove their public key from `authorized_keys` on every server, including shared accounts such as `ubuntu`, and end their open sessions.
</details>

---

[Previous: Networking](11-networking.md) · [Home](README.md) · [Next: Services](13-services.md)

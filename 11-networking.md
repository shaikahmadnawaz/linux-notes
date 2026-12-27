# Networking

## Recall

Troubleshoot from the bottom up and look closely at the first thing that fails:

| Step | Question | Command |
|---|---|---|
| 1 | Do I have an IP? | `ip a` |
| 2 | Do I have a route out? | `ip r` |
| 3 | Can I reach an IP? | `ping -c 3 1.1.1.1` |
| 4 | Does DNS work? | `dig +short example.com` |
| 5 | Is the port open? | `nc -zv example.com 443` |
| 6 | Does the app answer? | `curl -v https://example.com` |

If step 3 works and step 4 fails, the problem is DNS. If ping works but the port does not, suspect a firewall or a service that is down.

| Port | Service | Port | Service |
|---|---|---|---|
| 22 | SSH | 443 | HTTPS |
| 25 | SMTP | 3306 | MySQL |
| 53 | DNS | 5432 | PostgreSQL |
| 80 | HTTP | 6379 | Redis |

- `127.0.0.1` = this machine only. Listening on `0.0.0.0` = every IPv4 interface.
- Private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

This page covers the commands. For how it all works, see [networking-notes](https://github.com/shaikahmadnawaz/networking-notes).

## Commands

```bash
ip a                              # addresses (replaces ifconfig)
ip r                              # routes and default gateway
ss -tulnp                         # listening ports and their process (replaces netstat)
ss -tnp                           # established TCP connections

ping -c 3 host
traceroute host                   # the hops on the way
nc -zv host 443                   # is this TCP port open?

dig example.com                   # DNS lookup in detail
dig @1.1.1.1 example.com          # ask one particular DNS server
nslookup example.com
getent hosts example.com          # what programs see, includes /etc/hosts

curl -I https://example.com       # headers only
curl -v https://example.com       # connection and TLS details
curl -fsSLO https://example.com/file.zip   # download, fail on HTTP errors
wget https://example.com/file.zip

ssh -i key.pem user@host
scp file user@host:/tmp/
rsync -av dir/ user@host:/backup/dir/
```

For keys, `~/.ssh/config` and server settings, see [SSH](12-ssh.md).

`ss -tulnp` = **t**cp, **u**dp, **l**istening, **n**umeric, **p**rocess.

| File | Holds |
|---|---|
| `/etc/hosts` | Manual name to IP entries, normally checked before DNS |
| `/etc/resolv.conf` | DNS servers in use, often generated, so edits get lost |

Firewall: `ufw status` (Ubuntu), `firewall-cmd --list-all` (RHEL).

## Gotchas

- A failed `ping` does not prove the host is down. Many networks block it. Test the port.
- Connection refused = you got a "no" back, usually because nothing listens on that port. Timed out = no reply, usually a firewall or a wrong IP.
- If an app works locally but not from outside, it may be listening only on `127.0.0.1`. Check `ss -tulnp`, then the firewall and cloud security group.
- `dig` skips `/etc/hosts`, so it can disagree with what your app sees. Compare with `getent hosts`.
- `ss -p` shows other users' processes only with sudo.
- `ip addr add` does not survive a reboot. Use netplan or NetworkManager for permanent settings.

## Lab

```bash
export DEBIAN_FRONTEND=noninteractive    # no install questions
apt-get update && apt-get install -y iproute2 dnsutils curl netcat-openbsd python3
ip a ; ip r
dig +short example.com
curl -sI https://example.com | head -1
python3 -m http.server 8000 --bind 127.0.0.1 >/dev/null 2>&1 &
WEB=$!
sleep 1
ss -tulnp                                  # port 8000 on 127.0.0.1 only
nc -zv 127.0.0.1 8000
nc -zv 127.0.0.1 8001 || echo "refused: nothing is listening"
echo "127.0.0.1 myapp.test" >> /etc/hosts
getent hosts myapp.test
curl -sI http://myapp.test:8000 | head -1
kill $WEB
```

## Quiz

<details><summary>1. How do you find what is using port 8080?</summary>

`sudo ss -tulnp | grep :8080`, or `sudo lsof -i :8080`.
</details>

<details><summary>2. ping 1.1.1.1 works, ping google.com does not. What is wrong?</summary>

Most likely DNS. Check `/etc/resolv.conf`, then try `dig @1.1.1.1 google.com` to see whether only your configured server is failing.
</details>

<details><summary>3. What is the difference between "connection refused" and "connection timed out"?</summary>

Refused: a reply came back saying no, usually because nothing listens on the port. Timed out: nothing came back, usually a firewall dropping packets or a wrong address.
</details>

<details><summary>4. The app works with curl localhost on the server but not from your laptop. Why?</summary>

It may be bound to `127.0.0.1`, or a firewall or cloud security group blocks the port. In Docker, the port may not be published.
</details>

<details><summary>5. How many usable hosts are in a /24?</summary>

254: 256 addresses minus the network and broadcast addresses. AWS reserves 5 per subnet, leaving 251.
</details>

---

[Previous: Disks and storage](10-disks-and-storage.md) · [Home](README.md) · [Next: SSH](12-ssh.md)

# 2.5 — Networking Basics

## Checking connectivity

```bash
$ ping -c 4 google.com          # send 4 ICMP pings, then stop
$ curl -I https://example.com     # fetch just the HTTP headers
$ curl https://example.com          # fetch the full response body
$ wget https://example.com/file.zip  # download a file
```

## Inspecting network configuration

```bash
$ ip addr                 # show network interfaces and IP addresses (modern)
$ ifconfig                  # older equivalent (may need net-tools installed)
$ ip route                    # show the routing table
$ hostname -I                   # quick way to see your own IP(s)
```

## DNS

```bash
$ nslookup example.com        # basic DNS lookup
$ dig example.com               # detailed DNS lookup
$ dig +short example.com          # just the IP, no extra output
$ cat /etc/resolv.conf              # which DNS servers you're using
```

## Ports and connections

```bash
$ ss -tulpn              # list listening TCP/UDP ports + owning process (modern)
$ netstat -tulpn           # older equivalent
$ sudo lsof -i :8080         # what process is using port 8080?
```

`ss -tulpn` flags: `-t` TCP, `-u` UDP, `-l` listening only, `-p`
show process, `-n` show numeric ports instead of names.

## Transferring files over the network

```bash
$ scp file.txt user@remotehost:/home/user/       # secure copy TO remote
$ scp user@remotehost:/path/file.txt .              # secure copy FROM remote
$ scp -r myfolder user@remotehost:/home/user/         # copy a whole folder
$ rsync -avz myfolder/ user@remotehost:/backup/          # efficient sync, only sends diffs
```

## SSH — remote login

```bash
$ ssh user@remotehost                  # log in to a remote machine
$ ssh -p 2222 user@remotehost            # use a non-default port
$ ssh-keygen -t ed25519                    # generate an SSH keypair
$ ssh-copy-id user@remotehost                # install your public key on a remote host
```

Once your public key is installed on the remote host (`ssh-copy-id`),
you can log in without typing a password every time — much more secure
than password auth, and required by most production servers.

## Firewalls (a first look — more in the advanced section)

```bash
$ sudo ufw status               # Ubuntu's simple firewall frontend
$ sudo ufw allow 22/tcp           # allow SSH
$ sudo ufw enable                   # turn the firewall on
```

## Try It Yourself

- [ ] Ping a public site 4 times: `ping -c 4 1.1.1.1`
- [ ] Check your machine's own IP with `hostname -I` or `ip addr`
- [ ] Run `dig +short openai.com` (or any domain) and note the IP
- [ ] Run `ss -tulpn` and identify one service listening on a port
- [ ] Generate an SSH keypair with `ssh-keygen -t ed25519` (just press
      Enter through the prompts) and inspect `~/.ssh/id_ed25519.pub`

## Quiz

**Q1. What's the difference between `ping` and `curl`?**

<details>
<summary>Show answer</summary>
`ping` tests basic network reachability using ICMP packets — it doesn't
care about HTTP or any application-layer protocol. `curl` makes an
actual application-layer request (HTTP, FTP, etc.) and can show you
headers, status codes, and response bodies.
</details>

**Q2. Why is `rsync` often preferred over `scp` for repeated backups?**

<details>
<summary>Show answer</summary>
`rsync` only transfers the parts of files that have changed since the
last sync (delta transfer), making repeated backups of large directories
much faster than `scp`, which always copies everything from scratch.
</details>

**Q3. What does `ss -tulpn` show you that plain `ss` doesn't?**

<details>
<summary>Show answer</summary>
`-t`/`-u` restrict to TCP/UDP, `-l` shows only listening sockets, `-p`
shows the owning process, and `-n` shows numeric ports/addresses instead
of resolving names — together giving a concise "what's listening on
which port, run by which process" view.
</details>

---
Next: `06-intro-to-shell-scripting.md`

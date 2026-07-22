# 3.3 — Advanced Networking

## Firewalls: `ufw`, `iptables`, `nftables`

### ufw (Ubuntu's simple frontend)

```bash
$ sudo ufw default deny incoming
$ sudo ufw default allow outgoing
$ sudo ufw allow 22/tcp             # SSH
$ sudo ufw allow 80,443/tcp           # HTTP + HTTPS
$ sudo ufw allow from 192.168.1.0/24    # allow a subnet
$ sudo ufw enable
$ sudo ufw status verbose
```

### iptables (the underlying engine)

```bash
$ sudo iptables -L -n -v                   # list current rules
$ sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT   # allow SSH
$ sudo iptables -A INPUT -j DROP              # drop everything else (careful!)
$ sudo iptables-save > /etc/iptables/rules.v4   # persist rules
```

> ⚠️ When configuring firewalls over SSH, **always allow your own SSH
> port before enabling default-deny** — it's extremely easy to lock
> yourself out of a remote box this way.

## Reverse proxies (nginx example)

```nginx
# /etc/nginx/sites-available/myapp
server {
    listen 80;
    server_name myapp.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
$ sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
$ sudo nginx -t              # test config syntax before reloading
$ sudo systemctl reload nginx
```

## VPNs and tunnels

```bash
$ ssh -L 8080:localhost:80 user@remotehost     # local port forward
$ ssh -R 9000:localhost:3000 user@remotehost     # remote port forward
$ ssh -D 1080 user@remotehost                      # dynamic (SOCKS proxy)
```

Local forward (`-L`) lets you reach a service on the *remote* side as if
it were local. Remote forward (`-R`) does the opposite — exposes a
*local* service to the remote machine.

## TLS/SSL basics

```bash
$ openssl s_client -connect example.com:443       # inspect a TLS handshake
$ openssl x509 -in cert.pem -text -noout             # inspect a certificate
$ sudo certbot --nginx -d example.com                  # get a free Let's Encrypt cert
```

## Diagnosing connectivity issues — the systematic approach

```bash
$ ping -c 4 8.8.8.8              # 1. Is there network connectivity at all?
$ ping -c 4 example.com            # 2. Is DNS resolving?
$ traceroute example.com             # 3. Where along the path does it break?
$ curl -v https://example.com          # 4. Is the application layer responding?
$ ss -tulpn | grep :443                  # 5. Is the local service listening?
```

Working through these five steps in order (network → DNS → routing →
application → local binding) will resolve the vast majority of
"it's not working" networking issues.

## Try It Yourself

- [ ] Install nginx and configure `ufw` to allow only SSH (22) and HTTP (80)
- [ ] Enable `ufw` and confirm with `sudo ufw status verbose`
- [ ] Set up an SSH local port forward from your machine to a service on
      a remote host (or simulate with two local terminals + `nc -l 8000`)
- [ ] Run `openssl s_client -connect example.com:443 </dev/null` and
      find the certificate's expiry date in the output
- [ ] Deliberately break DNS resolution (edit `/etc/resolv.conf`
      temporarily) and walk through the 5-step diagnostic checklist to
      identify the failure point

## Quiz

**Q1. Why should you allow your SSH port before enabling a default-deny firewall on a remote server?**

<details>
<summary>Show answer</summary>
Because if the default-deny policy takes effect before an explicit SSH
allow rule, your current SSH connection (and any future one) gets
blocked, locking you out of the remote machine with no way back in
except console/recovery access.
</details>

**Q2. What's the difference between SSH local (`-L`) and remote (`-R`) port forwarding?**

<details>
<summary>Show answer</summary>
`-L` forwards a port on your local machine to a service reachable from
the *remote* end (accessing something remote as if local). `-R` does the
reverse — it exposes a service running on your *local* machine to the
remote host.
</details>

**Q3. In the 5-step network diagnostic checklist, why check DNS before the application layer?**

<details>
<summary>Show answer</summary>
Because a failure earlier in the chain (no connectivity, or DNS not
resolving) will also make application-layer checks fail, but for a
different underlying reason — testing in order isolates exactly where
the chain breaks instead of guessing.
</details>

---
Next: `04-security-and-hardening.md`

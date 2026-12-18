# 11 · Highway Network 🛣️ (Networking)

## 🎬 Story
Serverville is not alone. Highways connect it to other cities. To send a letter Nova must know: the **street address** (IP), the **road layers** (TCP/IP stack), which **neighbourhood** it belongs to (subnet), the **local postman** who knows house numbers (ARP), the **city planner** who hands out addresses (DHCP), the **signposts** (routing), the **phone book** (DNS), the **border guard** (firewall), and the **secret tunnel** (SSH).

---

## 📖 Concepts

### 1. The TCP/IP stack: a letter's journey
| Layer | Job | Examples |
|-------|-----|----------|
| 4 Application | the message itself | HTTP, SSH, DNS |
| 3 Transport | which program + reliability | TCP (reliable, ordered), UDP (fast, no promises); **ports** |
| 2 Internet | which machine, which route | IP (IPv4/IPv6), ICMP |
| 1 Link | the local hop | Ethernet, Wi-Fi, MAC addresses |

Each layer wraps the data in its own envelope (**encapsulation**); the receiver unwraps in reverse.
TCP opens a connection with a **3-way handshake**: SYN → SYN-ACK → ACK.

### 2. Subnetting: neighbourhood maths
An IPv4 address has 32 bits. **CIDR** `/24` means: the first 24 bits name the *network*, the rest name *hosts*.
| CIDR | Netmask | Addresses | Usable hosts |
|------|---------|-----------|--------------|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /30 | 255.255.255.252 | 4 | 2 |

Formula: addresses = 2^(32 − prefix); usable = that − 2 (network address + broadcast).
Example: `192.168.1.0/26` → blocks of 64: `.0–.63`, `.64–.127`, `.128–.191`, `.192–.255`.
Private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

### 3. Ethernet and ARP
Inside one network, delivery uses **MAC addresses**. **ARP** asks the whole street *"who has 192.168.1.1? tell me your MAC"* and caches the answer. (RARP, the reverse, is obsolete.)
```bash
ip neigh        # the ARP/neighbour cache
ip link         # interfaces + MACs
```

### 4. DHCP
A new device shouts "I need an address!" (**D**iscover → **O**ffer → **R**equest → **A**cknowledge, "DORA"). The DHCP server leases IP, gateway, DNS, lease time.
```bash
ip -4 addr          # my address
ip route            # default gateway line: "default via 192.168.1.1"
```

### 5. IP routing
Routing = "for this destination, which door do I use?" The kernel picks the **most specific matching route**; otherwise the **default gateway**.
```bash
ip route
ip route get 8.8.8.8          # shows exactly which path would be used
```

### 6. DNS resolution
Names → IPs. Order of lookup: local cache → `/etc/hosts` → DNS server from `/etc/resolv.conf` (or `resolvectl status`).
```bash
dig example.com            # full answer (install dnsutils / bind-utils)
dig +short example.com
dig MX example.com
getent hosts example.com
```

### 7. Netfilter (the firewall engine inside the kernel)
Tools on top: **nftables** (modern), `iptables` (legacy), `ufw`/`firewalld` (friendly).
Chains: input (to me), forward (through me), output (from me). Basic idea: *default deny, allow only what's needed.*
```bash
sudo ufw status
sudo ufw allow 22/tcp
sudo ufw enable
sudo nft list ruleset
```
> ⚠️ Remote server? **Allow SSH before enabling a firewall**, or you'll lock yourself out.

### 8. SSH
Encrypted remote shell (default port 22). Prefer **keys** to passwords.
```bash
ssh-keygen -t ed25519                  # creates ~/.ssh/id_ed25519 (private) and .pub
ssh-copy-id user@host                  # installs your public key
ssh user@host
ssh -L 8080:localhost:80 user@host     # tunnel: local 8080 → remote 80
```
Server config: `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `PermitRootLogin no`), then `sudo systemctl reload ssh`.
Never share the private key.

### 9. File transfer
```bash
scp file.txt user@host:/tmp/              # copy over SSH
scp -r folder user@host:/tmp/
rsync -avz --progress folder/ user@host:/backup/   # smart sync, only changes
sftp user@host                             # interactive
curl -O https://example.com/file           # download
wget https://example.com/file
```

---

## 🛠 Hands-on lab

```bash
ip -br addr ; ip route                    # who am I on the network?
ip route get 1.1.1.1
ip neigh
ping -c 3 127.0.0.1                       # myself
dig +short example.com
cat /etc/resolv.conf
sudo ss -tulpn                            # what is listening here?

# Subnet practice (do by hand, then check)
python3 -c "import ipaddress as i; n=i.ip_network('192.168.1.0/26'); print(n.num_addresses, n.netmask, list(n.hosts())[0], list(n.hosts())[-1])"

# SSH to yourself (needs openssh-server: sudo apt install -y openssh-server)
ssh-keygen -t ed25519 -f ~/.ssh/lab_key -N ""
cat ~/.ssh/lab_key.pub >> ~/.ssh/authorized_keys
ssh -i ~/.ssh/lab_key localhost 'echo hello from $(hostname)'

# rsync / scp to yourself
mkdir -p ~/serverville/src ~/serverville/dst && echo data > ~/serverville/src/a.txt
rsync -av ~/serverville/src/ ~/serverville/dst/
scp -i ~/.ssh/lab_key ~/serverville/src/a.txt localhost:/tmp/a.txt
```
Firewall mini-lab (on a VM, keep SSH allowed):
```bash
sudo apt install -y ufw
sudo ufw allow 22/tcp && sudo ufw enable
sudo ufw status verbose
```

---

## 🧠 Cheat-sheet
| Question | Command |
|----------|---------|
| My IP / route | `ip -br addr`, `ip route` |
| Neighbours (ARP) | `ip neigh` |
| Name → IP | `dig name` |
| Open ports | `ss -tulpn` |
| Remote shell | `ssh user@host` |
| Copy / sync | `scp` / `rsync -avz` |
| Subnet size | 2^(32 − prefix) − 2 |

## 🎯 Challenge
How many usable hosts are in `10.20.30.0/27`, and what are its first and last host addresses? Verify with Python's `ipaddress`. Then set up key-only SSH login to your own VM and confirm that password login is refused.

# VULN-LAB SESSION 01: Building the sealed lab
**Date:** 2026-12-05 (bridge) · 2026-12-16 09:12 → 13:15 CST (everything else) · **Status: complete**
**Machines touched:** pve-node1, new VM 199 `vuln-lab`, command (SSH only)
**Identifiers:** MACs, serials and secrets stay out of this repo (`xxxx`).

**Goal:** a place where I can run real 2026 CVEs, attack them and destroy them, with **no path** from a vulnerable app to
my real network or the internet. Before anything vulnerable runs, the isolation has to be *proven*, not assumed.

---

## 1. The sealed room: `vmbr99`
A Linux bridge is a virtual switch inside Proxmox. `vmbr0` is plugged into the real NIC (`nic0`), so it reaches VLAN 10,
OPNsense and the internet. A bridge with **no ports** is a switch with no uplink cable: whatever is plugged into it can only
talk to other things plugged into it.

**pve-node1 → System → Network → Create → Linux Bridge**
| Field | Value |
|---|---|
| Name | `vmbr99` |
| IPv4 / Gateway / IPv6 | empty |
| Bridge ports | **empty** (this is what seals it) |
| VLAN aware | ☐ |
| Comment | `isolated vuln lab` |

→ Create → **Apply Configuration**. Proxmox 9 applies with `ifreload`, which only adds what changed: Hermes and Wazuh on
`vmbr0` didn't drop.

```
ip -br a | grep vmbr99
```
One line, **no IP address**. In the Network list: Linux Bridge, Active Yes, Ports/Slaves and CIDR blank.

## 2. VM 199 `vuln-lab`
**Plan change:** Ubuntu 24.04 was the plan, but its ISO was no longer on `local` (cleared during the earlier disk-space work).
The only ISO there was **`debian-13.6.0-amd64-netinst.iso`**. Docker officially supports Debian 13 (trixie), and the Vulhub
apps run in their own containers, so the host OS doesn't matter to the exploits. I used Debian.

| Setting | Value | Why |
|---|---|---|
| VM ID / Name | **199** / `vuln-lab` | Far from 101/102, and "99" matches the bridge |
| Start at boot | ☐ | Only runs when I'm using it |
| OS | Debian 13.6 netinst (Type Linux, "7.x – 2.6 Kernel") | |
| Machine / BIOS / Agent | q35 / SeaBIOS / ☑ | Same as Wazuh |
| Disk | SCSI, **ssd500**, 80 GB, Discard ☑, IO thread ☑, SSD emulation ☑ | Discard matters: I'll pull and delete gigabytes of images |
| **Backup** | ☐ | Disposable. Stays out of the nightly PBS job |
| CPU / RAM | 4 cores, `host` / 8 GB | Raise RAM later for the heavy CVEs |
| Network | `vmbr0`, no tag, VirtIO | Temporary: online for the install only |

Address check before install (SERVERS has no DHCP, so static):
```
ping -c2 192.168.10.99      # from pve-node1 → 100% packet loss = free
```

## 3. Debian install (text mode in the Proxmox console)
The console used Debian's numbered-prompt installer: type the number + Enter, plain Enter = the default `[*]`.

| Screen | Answer |
|---|---|
| Network | DHCP fails (expected) → configure manually: `192.168.10.99/24`, gateway `192.168.10.1`, DNS `1.1.1.1 8.8.8.8` |
| Hostname / domain | `vuln-lab` / blank |
| Root password | **blank** → root locked, my user gets `sudo` |
| User | `vic` |
| Disk | Guided, entire disk, all files in one partition |
| Mirror | United States → `deb.debian.org` |
| **Software selection** | Default was `1 7 12` = desktop + **MATE** + utilities. Typed **`11 12`** (SSH server + standard utilities). Typed numbers *replace* the defaults |
| GRUB | Yes → `/dev/sda` |

**Trap avoided:** pressing Enter on software selection would have installed a full MATE desktop: gigabytes of disk and 1–2 GB
of RAM forever, on a box that only needs a terminal.

The VM is terminal only. While it's on `vmbr0`, SSH works from command (`ssh vic@192.168.10.99`) through the existing
OPNsense rule ADMINS → SERVERS_NET : 22. Once sealed, only the Proxmox Console reaches it.

## 4. Guest agent, Docker, Vulhub
```
sudo apt update
sudo apt install -y qemu-guest-agent curl git ca-certificates
sudo systemctl start qemu-guest-agent
```
Proxmox **VM 199 → Summary → IPs** showed `192.168.10.99`, so the agent is talking.

Docker from **Docker's own repository** (Debian's `docker.io` package is older):
```
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo nano /etc/apt/sources.list.d/docker.sources
```
```
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: trixie
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
```
```
sudo apt update             # → Get: https://download.docker.com/linux/debian trixie InRelease
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker vic # docker group = root on this box. OK here: disposable + sealed. Not on Hermes.
exit                        # log in again so the group applies
docker run --rm hello-world # → "Hello from Docker!"
```
The signing key is how apt proves the packages really come from Docker.

```
git clone --depth 1 https://github.com/vulhub/vulhub
ls vulhub/inetutils         # → CVE-2026-24061
docker pull kalilinux/kali-rolling
```

## 5. My own attacker image: `kali-lab`
The Kali base image is nearly empty, and once the lab is sealed it **can't `apt install` anything**. So the tools are baked
into an image while it's still online. `~/kali-lab/Dockerfile`:
```
FROM kalilinux/kali-rolling
RUN apt-get update && apt-get install -y --no-install-recommends \
    nmap netcat-traditional inetutils-telnet curl wget \
    python3 python3-requests python3-websocket \
    tcpdump iproute2 iputils-ping dnsutils jq git sqlmap nano ca-certificates \
 && rm -rf /var/lib/apt/lists/*
RUN apt-get update && apt-get install -y --no-install-recommends libcap2-bin && setcap -r /usr/lib/nmap/nmap && rm -rf /var/lib/apt/lists/*
CMD ["bash"]
```
```
docker build -t kali-lab ~/kali-lab
docker run --rm kali-lab nmap --version
```

### Problem: `exec: /usr/lib/nmap/nmap: Operation not permitted`
The first build worked (every package found), but nmap wouldn't start.
- Kali stamps nmap with **file capabilities** (`cap_net_raw`, `cap_net_admin`, `cap_net_bind_service`) so a normal user can
  send raw packets.
- Docker keeps **NET_ADMIN** out of containers on purpose.
- When a program asks for a capability the container isn't allowed, Linux refuses to start it at all.

**Fix:** the second `RUN` line removes the stamps (`setcap -r`). Inside the container I'm already root, and Docker's default
set still allows raw packets, so nmap works without them. The other fix, `--cap-add NET_ADMIN`, would hand every
attacker container more power than it needs.

After the rebuild (the big layer came from cache): **`Nmap version 7.99`** ✅

## 6. Proving the room is sealed
**VM 199 → Hardware → net0 → Edit → Bridge `vmbr99`.** The SSH session from command froze within seconds: proof #1.

From the Proxmox Console:
```
ping -c3 192.168.10.1                         # the gateway
ping -c3 1.1.1.1                              # the internet
docker run --rm kali-lab ping -c3 1.1.1.1     # from inside the attacker container
```
| Test | Result |
|---|---|
| command → VM (SSH) | Frozen / unreachable |
| VM → OPNsense 192.168.10.1 | `Destination Host Unreachable`, **100% packet loss** |
| VM → 1.1.1.1 | `Destination Host Unreachable`, **100% packet loss** |
| kali-lab container → 1.1.1.1 | **100% packet loss** |

The container test matters most: that's the path a real attack would take.

**Small snag:** the first `docker run` on the console said `permission denied … docker.sock`. That console login was
older than the `usermod`, so it didn't have the docker group yet (SSH did, because I had logged out and back in). Fixed by
logging out of the console and back in. The `systemd-ssh-generator … AF_VSOCK` lines on the console are harmless: systemd
looks for a VM-to-host socket Proxmox doesn't provide, and moves on.

## 7. The `clean` snapshot
```
sudo poweroff
```
- **Hardware → CD/DVD (ide2) → Do not use any media**: no installer boot, and no dependency on the ISO.
- **Snapshots → Take Snapshot:** `clean`, "Debian 13 + Docker + Vulhub + kali-lab image. NIC on vmbr99 (sealed)." → `TASK OK`.

The VM was off, so the snapshot is disk only. It was taken **sealed on purpose**: a Proxmox snapshot also saves the VM's
hardware config, including which bridge the NIC is on. Every rollback comes back on `vmbr99`, so going online is
always something I have to do deliberately.

---

## What I learned
- **Prove isolation before trusting it.** Three failed pings, with the container one counting most, are the evidence.
- **Snapshots save the hardware settings too**, so the restore point can decide the safe default.
- **File capabilities + Docker's limits** = `Operation not permitted`, even as root. Remove the stamps instead of adding powers.
- **Group membership only applies at the next login**, and every open session is its own login.
- **Read the defaults before pressing Enter**, especially in a text installer.


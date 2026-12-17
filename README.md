# Homelab

A homelab built from scratch, documented as a learning log and a portfolio — working toward a cloud network engineering role.

| At a glance | |
|---|---|
| **Rooms (VLANs)** | 3: home, servers, lab |
| **Firewall** | OPNsense, stateful, with Suricata intrusion detection |
| **Monitoring** | LibreNMS on 8 devices, central logs, alerts to my phone |
| **Hosting** | My websites, self-hosted on Proxmox (moved off AWS) |
| **Backups** | 3-2-1: nightly to a backup server on its own machine, plus offsite in Cloudflare R2 |
| **Documented** | 72 sessions in [`runbooks/`](runbooks/), plus the vuln-lab series in [`vuln-lab/`](vuln-lab/) |

**Contents:** [Goals](#goals) · [Network map](#network-map) · [How the lab reaches the internet](#how-the-lab-reaches-the-internet) · [Segmentation](#segmentation-a-sign-and-a-guard) · [Monitoring](#monitoring-and-alerts) · [Known gap](#known-gap) · [Hardware](#hardware) · [What's next](#whats-next) · [Something I learned](#something-i-learned)

## Goals

I want to be a cloud network engineer. This lab helps me get there by practicing with a real network — VLANs, routing, firewalls, and monitoring — so that when I get the job, I already have experience.

1. **Cut cloud costs** — done: every workload moved off AWS onto owned hardware, and EC2 is decommissioned.
2. **Own the infrastructure** — full control, top to bottom, instead of renting it.
3. **Build a security portfolio** — hands-on practice toward CompTIA Network+ (N10-009) and a WGU degree in cloud network engineering and security (AWS track), including a live honeypot that captured real internet attackers (now retired).

## Network map

> [!TIP]
> On GitHub, hover the diagram for zoom and pan controls. Click a room underneath to see every device in it.

```mermaid
flowchart TB
    internet(("Internet"))
    isp["WhiteSky<br/>apartment internet"]
    beryl["Beryl AX router<br/>192.168.8.1"]
    sw["SG300 switch"]
    fw["t655 · OPNsense firewall<br/>gateway for servers + lab"]

    internet --- isp --- beryl
    beryl ---|"gi1"| sw

    subgraph v1["VLAN 1 · home · 192.168.8.x"]
        mint["Mint<br/>old admin laptop"]
        cmd["command<br/>admin laptop"]
        mon["t640<br/>monitoring"]
        hp["HP printer<br/>deliberate foothold"]
    end

    subgraph v10["VLAN 10 · servers · 192.168.10.x"]
        pve["Proxmox host"]
        hermes["Hermes VM<br/>websites"]
        wz["Wazuh VM<br/>SIEM"]
        pbs["pbs · t640<br/>backup server"]
        pve --- hermes
        pve --- wz
    end

    subgraph v20["VLAN 20 · lab · 192.168.20.x"]
        tk["testkit · Kali<br/>test client"]
    end

    sw ---|"gi2"| pve
    sw ---|"gi9"| pbs
    sw ---|"gi4"| mint
    sw ---|"gi6"| mon
    sw ---|"gi7"| hp
    sw ---|"gi8"| cmd
    sw ===|"gi5 trunk<br/>VLAN 1 + 10 + 20"| fw
    sw ---|"gi3"| tk

    classDef lab fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    classDef home fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef srv fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    class tk,fw lab
    class mint,cmd,mon,hp home
    class pve,hermes,oc,pbs srv
    class internet,isp,beryl,sw edge
    style v20 fill:#FDF6F3,stroke:#993C1D,color:#4A1B0C
    style v1 fill:#F2FAF7,stroke:#0F6E56,color:#04342C
    style v10 fill:#F6F5FE,stroke:#534AB7,color:#26215C
```

| Line | Meaning |
|---|---|
| **Thick** | Trunk: one cable carrying two VLANs (802.1Q tagged) |
| **Dotted** | Parked VM, shut down for now |

| Color | Room | What lives there |
|---|---|---|
| 🟩 Green | VLAN 1 · home / management | My admin devices and the monitoring box |
| 🟪 Purple | VLAN 10 · servers | Proxmox and the websites |
| 🟧 Orange | VLAN 20 · lab | Test and attack machines. They can reach the internet only |

<details>
<summary><b>🟩 VLAN 1 · home / management · 192.168.8.x</b></summary>

| Port | Device | Address | Job |
|---|---|---|---|
| gi1 | Beryl AX router | 192.168.8.1 | Internet in and out, home WiFi (FBI #4 / #5), hands out home addresses |
| gi4 | Mint | 192.168.8.142 | My old admin laptop, being retired ([`SESSION-62`](runbooks/SESSION-62-mint-to-command-migration-and-mac-scrub-2026-11-21.md)) |
| gi5 | t655 (outside side) | 192.168.8.195 | The firewall's face toward home and the internet |
| gi6 | t640-mon | 192.168.8.24 | Monitoring: LibreNMS graphs, central logs, phone alerts |
| gi7 | HP OfficeJet Pro 8025e | 192.168.8.233 | **Deliberate foothold:** a networked printer left as it is, as an attack target ([`SESSION-60`](runbooks/SESSION-60-printer-foothold-command-admin-t640-agent-hermes-disk-2026-11-16.md)) |
| gi8 | command | 192.168.8.118 | My admin laptop (32 GB): SSH shortcuts and its own key for every device ([`SESSION-62`](runbooks/SESSION-62-mint-to-command-migration-and-mac-scrub-2026-11-21.md)) |
| — | SG300 switch | 192.168.8.165 | The switch's own management address |

</details>

<details>
<summary><b>🟪 VLAN 10 · servers · 192.168.10.x</b></summary>

| Port | Device | Address | Job |
|---|---|---|---|
| gi2 | Proxmox host (Lenovo M720q) | 192.168.10.2 | Runs the virtual machines |
| — | Hermes VM | 192.168.10.206 | Hosts my websites |
| — | Wazuh VM | 192.168.10.20 | SIEM: collects and analyzes security events from my machines ([`SESSION-59`](runbooks/SESSION-59-suricata-servers-openclaw-retired-backup-fix-wazuh-live-2026-11-15.md)) |
| — | vuln-lab VM | 192.168.10.99 (online only to download, sealed otherwise) | Disposable lab for exploiting real CVEs, on a bridge with no ports ([`vuln-lab/`](vuln-lab/)) |
| gi9 | pbs (HP t640) | 192.168.10.30 | Proxmox Backup Server: nightly, deduplicated backups of Hermes and Wazuh ([`SESSION-61`](runbooks/SESSION-61-backup-scare-and-proxmox-backup-server-2026-11-19.md)) |

Gateway: the firewall, 192.168.10.1 (OPNsense, since [`SESSION-57`](runbooks/SESSION-57-beryl-4.11-and-phase3-servers-behind-opnsense-2026-11-15.md)). It took the address over from the switch, so nothing inside the servers had to change. The Beryl's route for 192.168.10.0/24 points at the firewall (192.168.8.195), and only my admin laptops and the monitoring box are let in.

</details>

<details>
<summary><b>🟧 VLAN 20 · lab · 192.168.20.x</b></summary>

| Port | Device | Address | Job |
|---|---|---|---|
| gi3 | testkit (Kali) | 192.168.20.100–199 (DHCP) | Test client and attack box |
| gi5 | t655 (inside side) | 192.168.20.1 | Lab gateway: DHCP, DNS, stateful rules, Suricata IDS |

The lab's only way out is through the firewall.

</details>

## How the lab reaches the internet

**testkit → switch → firewall → switch → Beryl → internet**

testkit's cable is on gi3, so its first stop is the switch, and it leaves the switch tagged VLAN 20 (802.1Q). It goes to the guard (OPNsense on the t655), who sees the VLAN 20 tag, checks the rules, takes the label off, makes the return address its own address (NAT), and remembers the trip so the reply can come back the same way (stateful). Then the guard sends it back to the switch without the label, so it's on VLAN 1, and the switch passes it to the Beryl and out to the internet.

```mermaid
sequenceDiagram
    participant T as testkit<br/>(lab)
    participant S as SG300<br/>switch
    participant F as t655<br/>OPNsense
    participant B as Beryl<br/>router
    participant I as Internet
    T->>S: gi3, no tag
    S->>F: gi5 trunk, tagged VLAN 20
    Note over F: 1. check the rules<br/>2. remove the tag<br/>3. swap return address (NAT)<br/>4. remember the trip (state)
    F->>S: gi5 trunk, untagged (VLAN 1)
    S->>B: gi1
    B->>I: wall jack
    I-->>T: reply comes back the same way, let in because the firewall remembers the trip
```

> [!NOTE]
> The switch passes the same packet twice: once on the way to the firewall and once on the way out. On this path the switch only forwards. The firewall is the only thing checking rules.

## Segmentation: a sign and a guard

Each room has rules about where its traffic can go. Two different things enforce them:

- **The switch's rules are like a sign on a door.** They check every packet, every time, and don't remember anything (stateless).
- **The firewall is like a guard.** It checks the rules on the way out and remembers the trip, so the reply can get back in without needing its own rule (stateful).

```mermaid
flowchart LR
    lab["VLAN 20<br/>lab"]
    srv["VLAN 10<br/>servers"]
    home["VLAN 1<br/>home"]
    net(("Internet"))

    lab -->|"allowed · firewall"| net
    lab --x|"blocked · firewall"| srv
    lab --x|"blocked · firewall"| home
    srv -->|"allowed · firewall"| net
    srv --x|"blocked · firewall"| lab
    srv --x|"blocked · firewall"| home
    home -->|"admins + monitoring only · firewall"| srv

    classDef labc fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    classDef homec fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef srvc fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    class lab labc
    class home homec
    class srv srvc
    class net edge
```

| Room | Enforced by | Type | Can reach | Blocked from |
|---|---|---|---|---|
| 🟧 VLAN 20 · lab | Guard: OPNsense on the t655 | Stateful, every block logged | Internet only | Every private network, and the firewall itself |
| 🟪 VLAN 10 · servers | Guard: OPNsense (plus the old switch sign, `vlan10-policy`, as a second layer) | Stateful, every block logged | Internet only (replies to admins go back by state) | Home, lab, and the firewall itself |
| 🟩 VLAN 1 · home | Guard: OPNsense, for anything going to the servers | Stateful | Internet. Servers only from my admin laptops (SSH, Proxmox GUI, ping) and the monitoring box (SNMP, ping) | The servers, from every other device |

<details>
<summary><b>The firewall's lab rules (checked top to bottom, first match wins)</b></summary>

| # | Action | From | To | Why |
|---|---|---|---|---|
| 1 | Allow | Lab | Firewall, port 53 | Name lookups (DNS) |
| 2 | Allow | Lab | Firewall, ping | Troubleshooting |
| 3 | Block + log | Lab | The firewall itself | No logging in to the firewall from the lab |
| 4 | Block + log | Lab | Every private network | No home, no servers, nothing private |
| 5 | Allow + log | Lab | Anything else | The internet |

Everything not allowed is blocked by default.

</details>

### Why I took the switch's rule off the lab

I took the rule off because when something was blocked by the switch, it didn't report to the firewall. Now things go to the firewall and I can see it in the logs.

I found this during my first attack test: testkit tried to reach my laptop and was blocked, but the firewall's log showed nothing, because the switch had already stopped it. After I took the switch's rule off, the same test was still blocked, and this time it showed up in the logs.

> [!IMPORTANT]
> An attack stopped by a device that doesn't log is invisible. Nothing got weaker: the firewall blocks everything the switch rule did, and the rule is still saved on the switch, so it can go back on with one command.

## Monitoring and alerts

The **t640 (t640-mon)** is the lab's monitoring box. It does two jobs that work in opposite directions:

| | SNMP | Syslog |
|---|---|---|
| **Direction** | The t640 *asks* each device "how are you doing?" on a schedule | Devices *tell* the t640 "this just happened" |
| **Program on the t640** | LibreNMS | rsyslog |
| **What I get** | Health graphs for 8 devices | Firewall blocks, Suricata alerts, switch and router events, all in one place |

LibreNMS shows me how all of the devices and ports are doing: memory, temperature, CPU and more, and it uses SNMP. When the firewall blocks something, it ends up on the t640 because the logs go there, with rsyslog.

```mermaid
flowchart LR
    fw["t655 firewall<br/>blocks + Suricata alerts"]
    others["Switch · Beryl"]
    log["t640<br/>central logs (rsyslog)"]
    watch["ids-telegram<br/>watcher"]
    lnms["LibreNMS<br/>on the t640"]
    phone["My phone<br/>Telegram"]

    fw -->|"syslog"| log
    others -->|"syslog"| log
    log --> watch
    watch -->|"Priority 1–2 only<br/>max 1 per minute"| phone
    lnms -->|"device down, high temp…"| phone

    classDef labc fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    classDef homec fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    class fw labc
    class log,watch,lnms homec
    class others,phone edge
```

### Suricata: the camera on the lab and the servers

Suricata runs on the firewall and watches the lab's and the servers' traffic for known attack patterns. On the servers, the websites arrive through Cloudflare's encrypted tunnel, so Suricata can't read attacks against them. There it watches for signs that a server is already compromised: malware traffic, botnet servers, crypto-mining. It's in **IDS mode**: it raises an alert but doesn't block anything, so a bad rule can never break the network. The firewall rules do the blocking.

When Suricata sees something serious, the alert goes to the t640's logs, and a small watcher program sends it to my phone through Telegram. Each alert says how severe it is (priority 1 is highest) and which known attack pattern it matched.

<details>
<summary><b>A real alert from my lab</b></summary>

```
suricata: [1:2100498:7] GPL ATTACK_RESPONSE id check returned root
  [Classification: Potentially Bad Traffic] [Priority: 2]
  {TCP} 192.168.20.185:58802 -> 172.66.147.243:80
```

| Part | Meaning |
|---|---|
| `2100498` | The rule's ID. I can search the logs for it |
| `Priority: 2` | Severity: 1 = high, 2 = medium, 3 = low |
| `192.168.20.185 -> …:80` | testkit, talking to a website |

I triggered this one on purpose from testkit to prove the whole chain works, from the lab to my phone.

</details>

## Known gap

**Closed 2026-11-15.** Until then, any device on my home WiFi could reach the servers, including the Proxmox login page. I found it myself by opening Proxmox from my phone. The servers are now behind the firewall: only my admin laptops (SSH, Proxmox GUI) and the monitoring box (SNMP) get in, and the same phone test is now blocked and logged. Write-up: [`SESSION-57`](runbooks/SESSION-57-beryl-4.11-and-phase3-servers-behind-opnsense-2026-11-15.md).

**What's still open:** my admin laptops sit on the home network with everything else. Since [`SESSION-60`](runbooks/SESSION-60-printer-foothold-command-admin-t640-agent-hermes-disk-2026-11-16.md) a networked printer sits there too, on purpose: it can't reach the servers, but it can reach every admin laptop and device login page on the home network, and Suricata can't see that traffic because it never crosses the firewall. The next step is a separate management VLAN, so admin access needs a dedicated room, not just an allowed address.

## Hardware

| Device | Role | RAM | Notes |
|---|---|---|---|
| **Lenovo ThinkCentre M720q** (`pve-node1`) | Proxmox VE host | **64 GB** | Hermes (my websites) **20 GB** + Wazuh (my SIEM) **8 GB** + host ~4 GB → about 32 GB free. OpenClaw was retired in [`SESSION-59`](runbooks/SESSION-59-suricata-servers-openclaw-retired-backup-fix-wazuh-live-2026-11-15.md). Second NVMe (500 GB, `ssd500`) through a PCIe riser since [`SESSION-69`](runbooks/SESSION-69-m720q-pcie-riser-second-nvme-ssd500-2026-12-04.md) |
| **HP t655** (`t655-fw`) | Firewall | 16 GB | OPNsense 26.7: gateway for the servers and the lab, stateful rules, DHCP and DNS for the lab, Suricata IDS |
| **HP t640** (`t640-mon`) | Monitoring | 12 GB | Debian 13, key-only SSH: LibreNMS, central logs, phone alerts |
| **HP t640** (`pbs`) | Backup server | 8 GB | Proxmox Backup Server 4.2: incremental, deduplicated backups on a second machine. Backups land on a 465 GB salvaged HDD since the OS disk filled ([`SESSION-68`](runbooks/SESSION-68-pbs-full-mac-drive-imaged-second-datastore-2026-12-02.md)). Restore test passed ([`SESSION-70`](runbooks/SESSION-70-pbs-restore-test-and-old-datastore-removed-2026-12-04.md)) |
| **Cisco SG300-10** | Switch | — | VLANs and the trunk to the firewall. It no longer routes between rooms: the firewall does |
| **GL.iNet Beryl AX** | Edge router | — | Wired WAN with automatic WiFi failover (tested by pulling the cable: zero packets lost). Key-only SSH ([`SESSION-66`](runbooks/SESSION-66-beryl-key-only-pbs-retention-fix-and-catch-up-2026-11-25.md)) |
| **Lenovo 100e** (`testkit`) | Lab client | 4 GB (soldered) | Kali Linux: test and attack box on the lab VLAN |
| **"command"** (HP laptop) | Admin workstation | 32 GB | Took over admin work in [`SESSION-60`](runbooks/SESSION-60-printer-foothold-command-admin-t640-agent-hermes-disk-2026-11-16.md) when the old Mint laptop ran out of memory. Moved live from a 1 TB hard drive to a 256 GB NVMe in its native M.2 slot ([`SESSION-67`](runbooks/SESSION-67-command-to-nvme-live-migration-2026-12-01.md)) |
| **Dell Latitude 7430** (Windows) | Backup admin workstation | 32 GB | Used only when needed; Wazuh agent installed |
| **Mintstation** (old Dell, Mint) | Retired admin laptop → future lab target | 6 GB + 2.8 GiB zram | Replaced by command in [`SESSION-62`](runbooks/SESSION-62-mint-to-command-migration-and-mac-scrub-2026-11-21.md). RAM 4 → 6 GB with a stick from an old MacBook Pro (2026-11-24) |
| **HP OfficeJet Pro 8025e** | Practice target | — | Networked on purpose, the opposite of the Canon printer I took off the network |

**Backups (3-2-1):** every night Hermes and Wazuh go to a **Proxmox Backup Server on its own machine** (00:30), Hermes also goes to local storage on the second NVMe (02:00, moved off the root disk after it filled in [`SESSION-73`](runbooks/SESSION-73-secrets-scan-triaged-ip-in-phone-alerts-backups-off-root-2026-12-17.md)), and that copy is uploaded offsite to Cloudflare R2 (03:30). The backup client uses a token that can add backups but not delete them. A failed or warned backup on either machine sends a Telegram message to my phone ([`SESSION-63`](runbooks/SESSION-63-backup-alerts-to-phone-and-first-week-of-pbs-2026-11-22.md)). This came out of two silent backup failures caused by a full disk ([`SESSION-59`](runbooks/SESSION-59-suricata-servers-openclaw-retired-backup-fix-wazuh-live-2026-11-15.md), [`SESSION-61`](runbooks/SESSION-61-backup-scare-and-proxmox-backup-server-2026-11-19.md)).

**Retired:** a Hetzner VPS running four honeypots (Cowrie, Dionaea, mailoney, and a WordPress honeypot I built) that captured real attacker traffic. Final write-up: [`SESSION-43`](runbooks/SESSION-43-final-pull-and-lifetime-close-2026-10-30.md).

Details for each machine are in [`hardware/`](hardware/) and [`services/`](services/).

## What's next

- [x] Lab (VLAN 20) behind the firewall — [`SESSION-51`](runbooks/SESSION-51-phase1-vlan20-behind-opnsense-build-2026-11-12.md), proven in [`SESSION-52`](runbooks/SESSION-52-phase1-proven-first-red-blue-exercise-2026-11-13.md)
- [x] Monitoring, central logs, and alerts to my phone — [`SESSION-44`](runbooks/SESSION-44-t640-mon-syslog-snmp-firewall-librenms-2026-11-06.md) through [`SESSION-53`](runbooks/SESSION-53-suricata-ids-on-lab-first-detection-2026-11-13.md)
- [x] **Servers (VLAN 10) behind the firewall**: closes the known gap: [`SESSION-57`](runbooks/SESSION-57-beryl-4.11-and-phase3-servers-behind-opnsense-2026-11-15.md)
- [x] Suricata on the servers' traffic too: [`SESSION-59`](runbooks/SESSION-59-suricata-servers-openclaw-retired-backup-fix-wazuh-live-2026-11-15.md)
- [x] **Proxmox host RAM 16 → 64 GB**: [`SESSION-56`](runbooks/SESSION-56-ram-upgrade-64gb-openclaw-back-2026-11-13.md)
- [x] **Wazuh SIEM** live, first agents (Hermes, Proxmox): [`SESSION-59`](runbooks/SESSION-59-suricata-servers-openclaw-retired-backup-fix-wazuh-live-2026-11-15.md)
- [x] Wazuh agent on the monitoring box: [`SESSION-60`](runbooks/SESSION-60-printer-foothold-command-admin-t640-agent-hermes-disk-2026-11-16.md)
- [x] Wazuh agent on my admin laptop, first detection, and key-only SSH on the servers: [`SESSION-64`](runbooks/SESSION-64-mint-retired-key-only-ssh-command-agent-2026-11-22.md)
- [x] Firewall, Suricata IDS alerts and the Windows laptop in Wazuh (7 agents), tested end to end from the lab: [`SESSION-65`](runbooks/SESSION-65-firewall-and-windows-into-wazuh-2026-11-23.md)
- [x] **Wazuh tuned (complete)**: 231k alerts measured, three custom rules, real visitor IPs behind the Cloudflare tunnel, level 10+ alerts to my phone, vulnerability inventory 133k → 51k, Windows agent no longer drops events at boot: [`SESSION-72`](runbooks/SESSION-72-wazuh-tuned-real-ips-and-level10-to-phone-2026-12-15.md)
- [x] **First real outside attack triaged**: a secrets scan against my websites, nothing served; attacker IP now in my phone alerts; nightly backup moved off a full root disk: [`SESSION-73`](runbooks/SESSION-73-secrets-scan-triaged-ip-in-phone-alerts-backups-off-root-2026-12-17.md)
- [x] Backups on a separate machine (Proxmox Backup Server): [`SESSION-61`](runbooks/SESSION-61-backup-scare-and-proxmox-backup-server-2026-11-19.md)
- [x] Backup failures reach my phone (Proxmox + PBS → Telegram): [`SESSION-63`](runbooks/SESSION-63-backup-alerts-to-phone-and-first-week-of-pbs-2026-11-22.md)
- [x] Restore test passed (full VM, new VMID, network disconnected): [`SESSION-70`](runbooks/SESSION-70-pbs-restore-test-and-old-datastore-removed-2026-12-04.md)
- [x] RAM tested (memtest, 0 errors), monitoring box 4 → 12 GB: [`SESSION-58`](runbooks/SESSION-58-memtest-ram-moves-and-snmpd-boot-race-2026-11-15.md)
- [x] Firewall RAM 4 → 16 GB: [`SESSION-58`](runbooks/SESSION-58-memtest-ram-moves-and-snmpd-boot-race-2026-11-15.md)
- [x] **Sealed vuln lab** for running real 2026 CVEs: bridge with no ports, Debian + Docker + Vulhub + Kali, isolation proven, `clean` snapshot: [`vuln-lab/SESSION-01`](vuln-lab/SESSION-01-sealed-lab-build-2026-12-16.md)
- [ ] Attack the printer from the lab, then harden it one control at a time
- [ ] **Put all of the admin dashboards on their own VLAN** (a management VLAN), so only my admin devices can reach them

## Repo structure

| Folder | What's in it |
|---|---|
| [`runbooks/`](runbooks/) | Session-by-session build logs: not just *what* I did but *why*, including mistakes and how I found them |
| [`hardware/`](hardware/) | One page per machine: specs, ports, addresses, config |
| [`services/`](services/) | Per-VM and per-service reference docs (current state, not history) |
| [`vuln-lab/`](vuln-lab/) | Its own numbered series: spin up a real vulnerable app in a sealed VM, exploit it, detect it, patch it, destroy it |

Every session is written as if someone else — a hiring manager, or future me — needs to understand the reasoning, not just the commands.

## Something I learned

When I finished the OPNsense setup wizard, I lost access to the web GUI. The wizard had turned the packet filter back on, and there was no rule allowing my laptop in. I used `pfctl -d` to disable the filter, added a pass rule for my laptop only, turned it back on with `pfctl -e`, and reloaded the page to prove the rule worked with the filter on. Now when I'm locked out, I check whether the filter is enabled and what rules exist first.

More in `runbooks/` — especially `SESSION-42`, which covers two other near-misses from the same build.

# SESSION 65: The firewall, its IDS and the Windows laptop feed Wazuh, and a diagnosis that was wrong
**Dates:** 2026-11-23 → 2026-11-25
**Machines touched:** pbs, pve-node1, Windows laptop (Latitude 7430), t655-fw (OPNsense), testkit (Kali), hermes (read only)
**Identifiers:** passwords, keys, MACs and serials are never written here. Credentials are in Apple Passwords.

**Continuity:** follows `SESSION-64`. Wazuh had 5 agents. This session brings it to **7**, closes the "SSH logins on Proxmox
don't reach Wazuh" item from SESSION-59, and gets the firewall's intrusion detection into the SIEM.

---

## 1. The journald fix that wasn't needed
SESSION-64 compared command (logins visible in Wazuh) with Proxmox/PBS (logins only in journald) and concluded the agents
weren't reading journald. The plan was a `<localfile>` block on PBS:
```
cp /var/ossec/etc/ossec.conf /root/ossec.conf.bak.2026-11-23
nano /var/ossec/etc/ossec.conf        # added a journald <localfile> block
systemctl restart wazuh-agent
# Job for wazuh-agent.service failed …
# wazuh-execd: ERROR: (1226): Error reading XML file 'etc/ossec.conf' … Configuration error. Exiting
```
A typo in the added XML stopped the agent. But Wazuh's event list had the answer before anyone edited anything:

| Time | Agent | Event |
|---|---|---|
| 06:20:55 | pbs | `sshd: authentication success` |
| 06:20:55 | pbs | `PAM: Login session opened` |
| 06:25:43 | pbs | `Wazuh agent stopped` (the failed restart) |

**PBS's SSH logins were already reaching Wazuh.** pve-node1 showed the same. Current agent installs already read journald
on systems with no `/var/log/auth.log`. The SESSION-59 blank search had another cause, most likely a time window too
narrow, or a test from before the agent was fully enrolled.

Fix: put the backup back, restart, `active`.
```
cp /root/ossec.conf.bak.2026-11-23 /var/ossec/etc/ossec.conf
systemctl restart wazuh-agent
```
**Lessons: check whether the data is already there before adding config. And back up before every edit:** the backup
turned a broken agent into a 30-second fix.

---

## 2. Windows laptop: the 6th agent
Firewall rule 11 (`ADMINS → 192.168.10.20` TCP 1514/1515, SESSION-64) already covered it.
- PowerShell **as Administrator**: `Test-NetConnection 192.168.10.20 -Port 1515` → `TcpTestSucceeded : True`.
- Dashboard → Deploy new agent → Windows (MSI), server `192.168.10.20`, name `windows` → the generated command in admin
  PowerShell → `NET START WazuhSvc`.
- Agent active. Done solo from a written runbook.

---

## 3. The firewall and Suricata: the 7th agent
### 3.1 Plugin
OPNsense → System → Firmware → Plugins → **`os-wazuh-agent`** → Services → Wazuh Agent → **Settings** (advanced mode).
A firewall config backup was downloaded first.

| Field | Value | Why |
|---|---|---|
| Enable | ☑ | |
| Manager hostname | `192.168.10.20` | |
| Agent hostname | `t655-fw` (shows as `t655-fw.lan`) | |
| Protocol / port | TCP / 1514 | |
| Applications | `audit` (logins, config changes) | **Not** the firewall filter log: thousands of lines an hour, would grow Wazuh's disk and the nightly backups, and t640-mon already has it |
| Intrusion detection events | ☑ | Suricata alerts: the goal |
| **Logcollector remote commands** | **☐ off** | It lets the Wazuh manager tell the firewall to run commands. If Wazuh were compromised, the firewall would be too |
| Active response | off | Would let Wazuh change firewall rules |

No new firewall rule: connections the firewall itself starts are allowed out. Agent started 07:44:02.

First events: four **"Host-based anomaly detection event (rootcheck)"**. Wazuh's rootkit check was written for Linux and often
flags normal FreeBSD files on OPNsense. To review (`full_log`) and tune, not to panic about.

### 3.2 Testing it: when the test site is gone
The usual test (`curl http://testmynids.org/uid/index.html`, which returns `uid=0(root)…`) failed: **the domain had lapsed
and was for sale.** Before blaming the rules:
- **Ruleset check:** IDS → Download → `ET open/emerging-attack_response` ✓ enabled since 11-15.
- **Path check:** Suricata watches the LAB and SERVERS interfaces only. Kali had been on the Beryl's Wi-Fi for the printer
  scan, and that path never touches the firewall. So: `ip -br a`, Wi-Fi off (`nmcli radio wifi off`), cable in gi3,
  address `192.168.20.x`.

The rule, **"GPL ATTACK_RESPONSE id check returned root"**, matches the text `uid=0(root)` in any unencrypted traffic, not one
website. So the test was rebuilt by sending the text ourselves:
```
curl -d 'uid=0(root)' http://example.com
```
| Where | Result |
|---|---|
| OPNsense → Intrusion Detection → Alerts | ✅ "GPL ATTACK_RESPONSE id check returned root", source 192.168.20.x |
| Wazuh → Threat Hunting → `agent.name:t655-fw.lan and rule.groups:suricata` | ✅ same alert, about a minute later |

**Lab → firewall IDS → Wazuh agent → SIEM, end to end.**

---

## 4. Also this stretch
- **Hermes SSH, read-only look:** no active `PasswordAuthentication`/`PermitRootLogin` lines anywhere (all commented, so
  defaults apply and passwords are allowed). The folder has a file Hermes made itself (`…hermes-hardening.conf`) plus Red Hat's
  `40-redhat-crypto-policies.conf` and `50-redhat.conf`. **Decision: Hermes stays as it is.** Only `ADMINS` can reach its
  port 22.
- **PBS "estimated full"** went from 19 hours (SESSION-63) to 2 days and rising: the estimate settling, as predicted.
- **README hardware table:** a RAM column for every machine, and Proxmox's real split (Hermes 20 + Wazuh 8 + host ~4, about
  32 GB free). `m720q.md` had still counted the retired OpenClaw's 12 GB.

## 5. State at end of session
| | |
|---|---|
| Wazuh agents | **7:** hermes, pve-node1, t640-mon, pbs, command, windows, t655-fw |
| Sources | Linux auth (file or journald), Windows security events, OPNsense audit, **Suricata alerts** |
| Not sent on purpose | Firewall filter log (volume; it's on t640-mon) |

## 6. Lessons learned
- **Check whether the data is already there** before adding config to collect it.
- **Back up before every edit.** A typo stopped an agent; the backup fixed it in seconds.
- **A signature matches bytes on the wire, not a website.** When the test site died, the test was rebuilt.
- **An IDS only sees traffic that crosses it.** Check the client's path (`ip -br a`) before blaming the rules.
- **Turn off what lets the SIEM command the firewall.** A monitoring tool shouldn't be a way to take over the firewall.
- **Collect on purpose.** Leave out high-volume logs that are already stored elsewhere.

## 7. Next
1. Key-only SSH on the Beryl.
2. Review the firewall's rootcheck events; tune out FreeBSD false positives.
3. SSD day: restore tests, second VM storage, LibreNMS 2FA.
4. Sunday: PBS usage after adding a 7th source.

# pbs — HP t640 Thin Client (Proxmox Backup Server)

Status: **Built 2026-11-21 (SESSION-61).** Receives nightly backups of Hermes (VM 101) and Wazuh (VM 102) from pve-node1.
Was the cold spare for t640-mon; repurposed because a backup on a second machine is worth more than a spare.

## Role
Backup target only. Not a Proxmox VE node (no cluster, no VMs). Copy 2 of 3 in the 3-2-1 plan:
the VMs on pve-node1 · **this box** · Cloudflare R2 offsite.

## Hardware
| Item | Value |
| --- | --- |
| Model | HP t640 Thin Client |
| Serial | xxxx |
| CPU | AMD Ryzen Embedded R1505G — 2 cores / 4 threads |
| RAM | **8 GB** DDR4 (2 × 4 GB from the spares box) |
| Storage | 128 GB M.2 2280 **SATA** SSD — OS only (old datastore `homelab` deleted 2026-12-04, root 100% → 5%, SESSION-70) · **465 GB 2.5" HDD over USB 3 (UASP)** — datastore `homelab-hdd` since 2026-12-02 (SESSION-68) |
| Wired NIC | Realtek r8169 → `nic0` (pinned interface names) |
| LAN MAC | xx:xx:xx:xx:xx:xx |
| Power | HP 19.5 V / 2.31 A barrel brick (4.5 mm blue tip). On 24/7 |

## Network
| Item | Value |
| --- | --- |
| Switch port | SG300 **gi9**, VLAN 10 access (description `pbs`) |
| Address | **192.168.10.30/24** static, gw 192.168.10.1 (OPNsense), DNS 1.1.1.1 |
| Hostname | `pbs.lan` |
| GUI | https://192.168.10.30:8007 — reachable from `ADMINS` via WAN rule 5 (`ADMIN_PORTS` = 22, 8006, 8007) |

## Software
| Item | Value |
| --- | --- |
| OS | Proxmox Backup Server **4.2** (4.2.15, kernel 7.0.14-31 since 2026-12-05, SESSION-71), ext4, No-Subscription repo (enterprise disabled) |
| Datastores | **`homelab-hdd`** on the USB HDD (465 GB, ext4, nightly backups since 2026-12-02; 38.92 GB used, dedup 12.69 on 2026-12-04) · ~~`homelab`~~ on the root filesystem: filled to 100% 2026-12-02, **deleted 2026-12-04** after the restore test (SESSION-70) |
| Retention `homelab` (history, deleted) | **keep last 3 · daily 5 · weekly 2 · monthly 1** since 2026-11-27 (was 3/7/4/3: 70% full at ~7 GB/night — sized wrong, SESSION-66) |
| `homelab-hdd` jobs | prune **04:00** keep last 3 · daily 7 · weekly 4 · monthly 3 · GC **04:30** · verify **Sun 05:00** (skip verified, 30 days) |
| Verify job | Sun 04:00, skip verified, re-verify after 30 days |
| Backup client | user `pve-backup@pbs`, token `pve-backup@pbs!pve-node1`, role **DatastoreBackup** on `/datastore/homelab-hdd` (was also on the deleted `homelab`) (user + token: a token's rights are the intersection with its user's, SESSION-68). Cannot delete or prune. Secret in Apple Passwords |
| On pve-node1 | storage **`pbs-hdd`** (job **00:30**, VMs 101 + 102, keep-all). `pbs-homelab` removed 2026-12-04. Fingerprint pinned on both |
| SNMP | snmpd on 192.168.10.30:161, v2c read-only, unique community, answers only t640-mon. LibreNMS device |
| Wazuh | agent `pbs` (manager 192.168.10.20) |

## Known limits
- No redundancy on either disk. R2 is the other copy.
- The datastore HDD is on USB: if it drops, the backup fails loudly (Telegram). Bare on an adapter for now; enclosure to come.
- ~~Datastore on the root filesystem~~: fixed 2026-12-04, the datastore is on its own disk now. LibreNMS "Space on / ≥90%" still watches root.
- Logs to journald (no /var/log/auth.log). **SSH logins do reach Wazuh**: the agent install already reads journald (found 2026-11-23, SESSION-65; no config change needed).
- **Key-only SSH** since 2026-11-22: `/etc/ssh/sshd_config.d/10-hardening.conf` (PermitRootLogin prohibit-password, no passwords) (SESSION-64).

## Next
- [x] Full VM restore test: wazuh → 901 and hermes → 902 on `ssd500`, NIC disconnected, Hermes booted with its files, both destroyed (2026-12-04, SESSION-70)
- [x] Notifications: webhook `telegram` + matcher `pbs-to-telegram` (error, warning) → phone (SESSION-63)
- First week: 40% used after the first full backups, dedup factor 5.14; Wazuh incremental ~1.4 GiB/night (SESSION-63)
- [ ] UPS
- 2026-11-27 measured: nightly changed blocks Wazuh ~9.7 GiB, Hermes ~7.5 GiB; on-disk 63.6 GiB, dedup 16.7. One storage slot only (2nd M.2 slot is E-key 2230 Wi-Fi) (SESSION-66).

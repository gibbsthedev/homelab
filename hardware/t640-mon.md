# t640-mon — HP t640 Thin Client (monitoring box)

Status: **Built 2026-10-29. Syslog receiver, SNMP polling and host firewall live 2026-11-06.** LibreNMS live and validating clean 2026-11-07, monitoring the SG300. See SESSION-44 and SESSION-45.

## Role
Internal monitoring host: LibreNMS (SNMP polling of the SG300 and OPNsense), central syslog,
later NetFlow / Zeek. Sits inside the network — no ports exposed to the internet.

Roles were swapped with the t655 on 2026-10-29. This box got monitoring because its real
SATA SSD handles constant log/graph writes far better than the t655's eMMC-style flash,
and its outdated-then-updated BIOS matters less on an internal box than at the edge.

## Hardware
| Item | Value |
| --- | --- |
| Model | HP t640 Thin Client |
| Product no. / SKU | xxxx (t640/NoOS/128GF/4GRW TC) |
| Serial | xxxx |
| CPU | AMD Ryzen Embedded R1505G — 2 cores / 4 threads |
| RAM | **12 GB** since 2026-11-15: 8 GB (Top-Slot 1, Channel A) + 4 GB (Top-Slot 2, Channel B), DDR4-2400. 2 slots, 32 GB max. ~2 GB reserved by the integrated GPU (UMA), so `free -h` shows 9.6 Gi. RAM is under the large perforated cover (friction fit). Open: rear port cover off → hold the green tab → lift the side panel (SESSION-58) |
| Storage | SSSTC CVB-8D128-HP — 128 GB M.2 **SATA** SSD (`sda`), standard and swappable |
| Wired NIC | Realtek RTL8111/8168 `[10ec:8168]` → `enp1s0f0` |
| Wi-Fi | Intel AX200 (unused) |
| LAN MAC | xx:xx:xx:xx:xx:xx |
| Power | HP 19.5 V / 2.31 A barrel brick |

## Network
| Item | Value |
| --- | --- |
| Switch port | SG300 **gi6**, VLAN 1 (default access) |
| Address | 192.168.8.24/24, DHCP from Beryl, reserved to the MAC above |
| Hostname | `t640-mon` (domain `lan`) |
| Access | `ssh t640-mon` from **command** (its own `~/.ssh/id_ed25519`, added to `authorized_keys` with `>>` via Mint, SESSION-62). Mint's key removed 2026-11-22: **only command** is trusted (SESSION-64) |

## OS
- Debian 13 (trixie), netinst 13.7.0, kernel 6.12.113+deb13-amd64
- No desktop; SSH server + standard system utilities only
- Root login disabled (installer root password left blank), user `scgiky` has sudo
- Apt: deb.debian.org (trixie, trixie-updates) + security.debian.org
- unattended-upgrades enabled
- `/etc/sysctl.d/10-quiet-console.conf`: `kernel.printk = 3 4 1 3`
- `/etc/ssh/sshd_config.d/10-hardening.conf`: `PasswordAuthentication no`, `PermitRootLogin no`
  (tested with a second session before closing the first)

## Services (2026-11-06)
| Service | Detail |
| --- | --- |
| Host firewall | nftables, **default deny inbound**. Allow: established/related, loopback, TCP 22+80 from **command only** (`.118` wired / `.213` Wi-Fi). Mint removed 2026-11-22 (SESSION-64), UDP 514 from the switch (`.165`), t655-fw (`.195`) and the Beryl (`.1`) only, ICMP/ICMPv6. Forward: drop. Output: accept. `/etc/nftables.conf`, enabled at boot |
| Syslog receiver | rsyslog, UDP 514 (`/etc/rsyslog.d/10-remote.conf`), one file per sender IP in `/var/log/remote/`. Senders: SG300 (.165), t655-fw (.195, OPNsense filterlog), Beryl (.1, OpenWrt logread: DHCP, Wi-Fi assoc/deauth, WAN events) |
| Log rotation | `/etc/logrotate.d/remote`: daily, 14 days, compressed |
| SNMP client | `snmp` package; polls SG300 v2c read-only. Community string in Apple Passwords, **not here** |
| Database | MariaDB 11.8.6, **127.0.0.1:3306 only**. DB `librenms`, user `librenms@localhost` (rights on that DB only). Password in Apple Passwords |
| PHP | 8.4.27. Dedicated FPM pool `[librenms]` runs as `librenms`; socket `/run/php-fpm-librenms.sock` (owner `www-data`, mode 0660) |
| LibreNMS | 26.10.0 in `/opt/librenms`, owned by system user `librenms`. Web UI `http://192.168.8.24` (Mint only). Non-default admin username. Validate: clean |
| Web server | nginx, `/etc/nginx/sites-enabled/librenms.conf`: root `/opt/librenms/html`, `allow` command `.118` only (Mint removed 2026-11-22, SESSION-64), `deny all`. Backup copies go in `/root/`, never inside `sites-enabled`, dotfiles denied |
| Scheduling | `librenms-scheduler.timer` (every minute), `/etc/cron.d/librenms` (5-min polling + daily update), `/etc/logrotate.d/librenms` |
| Python deps | From **apt**, not pip: python3-pymysql, -dotenv, -redis, -setuptools, -psutil, -command-runner |
| Monitored devices | 6: + t655-fw `.8.195` (2026-11-09, SESSION-47). Earlier 5 (SESSION-46): SG300 `.8.165`, pve-node1 `.10.2`, itself `.8.24`, docker-agents `.10.10`, hermes `.10.206`. SNMP v2c, unique community per device, held in LibreNMS's credential store |
| Own SNMP agent | snmpd on `127.0.0.1:161` + `192.168.8.24:161`, answers only itself. Added by real IP, not 127.0.0.1 (LibreNMS sees every host's loopback as a duplicate). **Override** `/etc/systemd/system/snmpd.service.d/override.conf`: `After/Wants=network-online.target`, `Restart=on-failure`, `RestartSec=10`. Without it snmpd lost the race with DHCP at boot and stayed down (SESSION-58) |
| Wazuh agent | 4.14.10, manager 192.168.10.20 (OPNsense WAN rule MONITOR → .20 TCP 1514/1515). `<address>` was first set to this box's own IP (`ERROR 1208`); fixed + restart (SESSION-60) |
| Timezone | America/Chicago (system + both php.ini files); NTP synced |

## BIOS
| Item | Value |
| --- | --- |
| Before | AMI M43 v01.09 (06/09/2021) |
| After | M43 v01.24 — SoftPaq sp173784 (2026-10-29) |
| BIOS Update setting | Returned to **Disable** after flashing |

### How the BIOS was updated (no Windows on the t640)
1. HP's supported flash tools need Windows **on the thin client itself**. Running
   `M43_0124.exe` on the Windows laptop tried to load `amifldrv64.sys`, which Windows'
   vulnerable-driver blocklist blocked. **The blocklist was left ON** — wrong machine, and
   disabling a security control globally to fix a local problem is never the answer.
2. F10 → File → **Flash System BIOS** with hand-built USB layouts failed ("file missing or damaged").
3. Read HP's ToolLess procedure and translated each Windows step to Linux:
   - `mountvol x: /S` + `xcopy ...\ToolLess\HP x:\EFI\HP` → `cp -r HP /boot/efi/EFI/`
   - `BiosConfigUtility64.exe /set:EnableToollessUpdate.txt` (sets `BIOS Update = *Auto`) →
     F10 → File → **BIOS Config Utility → Save Current Setting to File in ESP**, which writes
     `/boot/efi/EFI/HP/UefiBCU/hpisetup.txt`.
4. That file is **UTF-16LE with a BOM (`ff fe`)** — plain `grep` sees nothing. Converted with
   `iconv`, moved the `*` from `Disable` to `Auto` under `BIOS Update`, converted back, re-added the BOM.
5. F10 → BIOS Config Utility → **Restore Former Setting from File in ESP** → Save Changes and Exit.
   On reboot, HP's own flasher ran from `EFI\HP` (4096 blocks).
6. Same edit in reverse to set `BIOS Update` back to `Disable`.

**Gotcha:** after the flash, *neither* the old Debian install nor the Debian installer would
boot — the kernel hung right after `EFI stub: Measured initrd data into PCR 9`.
`nomodeset` and removing `vga=788` did not help. **F10 → File → Apply Defaults and Exit**
fixed it. Lesson: after an HP BIOS flash, load defaults before blaming the OS.

## Known harmless noise
`ACPI BIOS Error (bug): AE_AML_BUFFER_LIMIT ... \_SB.WMID.WQBE` at boot — bug in HP's WMI
ACPI tables (hotkey/BIOS-settings interface). Logged, ignored; hidden from the console via printk.

## Next
- [x] RAM 4 → 12 GB (+8 GB in the empty top slot) — 2026-11-15, SESSION-58
- [x] snmpd survives reboot (boot race with DHCP fixed by retry override) — 2026-11-15, SESSION-58
- [ ] Optional: `allow-hotplug` → `auto` for the main interface; lower the UMA frame buffer in BIOS
- [x] Beryl DHCP reservation 192.168.8.24 ↔ xx:xx:xx:xx:xx:xx (2026-10-29)
- [x] rsyslog receiver + 14-day rotation, SG300 sending (2026-11-06)
- [x] SNMP v2c read-only from SG300, restricted to this host (2026-11-06)
- [x] nftables default-deny host firewall, tested from Windows (blocked) (2026-11-06)
- [x] LibreNMS Parts 6–8: nginx (Mint-only), scheduler/cron/logrotate, web installer, Validate clean (2026-11-07)
- [x] SG300 added as device 1 (2026-11-07)
- [x] Added pve-node1, t640-mon itself, VM 100, VM 101 — 5 devices (2026-11-08, SESSION-46)
- [ ] Beryl as device (deferred — default `public` community, gateway risk)
- [ ] **2FA on the LibreNMS admin** (deferred until devices are added — accepted risk, see SESSION-45 §6)
- [x] OPNsense (t655-fw) added as SNMP (2026-11-09) and syslog source (2026-11-10, SESSION-48); nftables 514 now allows { .165, .195 }
- [x] Beryl (beryl-ax) added as SNMP device 7 and syslog source (2026-11-11, SESSION-50); nftables 514 = { .1, .165, .195 }
- [x] Alerts → Telegram (operation "Telegram – notify" on every rule, 2026-11-11)
- [x] Alert rules: "Space on / ≥90% / ≥95%" (5-min delay, recovery on); expected-down ports ignored (2026-11-08)
- [ ] Alert rules for non-root mounts + Proxmox thin pool (Telegram transport done 2026-11-11, see above)

## Findings 2026-11-13 (SESSION-53)
- Firewall log now carries **Suricata alerts** too: `grep suricata /var/log/remote/192.168.8.195.log`
- [x] `/var/log/remote/` locked: files `0640 root:adm`, dir `0750` (rsyslog `fileGroup/fileCreateMode`, logrotate `create 0640 root adm`); scgiky in `adm` — SESSION-54
- [x] `ids-telegram.service`: Suricata Priority 1–2 → Telegram, 1 msg/min — SESSION-53. Since SESSION-54 runs as system user **idsalert** (in `adm`), env `root:idsalert 0640`, systemd sandbox, `systemd-analyze security` **1.7 OK**

## Findings 2026-11-16 → 19 (SESSION-60)
- [x] Third Wazuh agent (after hermes, pve-node1)
- [x] command (.118) allowed in nftables and nginx; its Wi-Fi .213 in nftables (confirmed command's, not the phone's, 2026-11-19)
- [x] SSH from command with its own key (SESSION-62)
- [x] Mint's .142/.186 dropped from nftables + nginx, Mint's key removed (SESSION-64)
- [x] PBS (192.168.10.30) added as LibreNMS device 8 (SESSION-61). The spare t640 is no longer a cold spare for this box: it became `pbs`
- Printing (SESSION-66 catch-up): `cups-browsed` disabled (it auto-created a `Canon_MG3600_series_USB` queue from ipp-usb's localhost announcement); clients use the `MG3620` queue (old Mint: raw). Open: an extra blank page after every job (server/driver side, Gutenprint suspected).

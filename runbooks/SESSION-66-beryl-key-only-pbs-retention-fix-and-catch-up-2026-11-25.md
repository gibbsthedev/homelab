# SESSION 66: Key-only SSH on the router, a backup-retention mistake corrected, and catching up the log
**Dates:** 2026-11-25 → 2026-11-29
**Machines touched:** Beryl AX, pbs, pve-node1, t655-fw (read only), t640-mon (printing), Mintstation (old Dell)
**Identifiers:** passwords, keys, MACs and serials are never written here. Credentials are in Apple Passwords.

**Continuity:** follows `SESSION-65`. Also records things done in side chats (printing, salvaged hardware) that never made a
write-up, so the repo matches reality.

---

## 1. Key-only SSH on the Beryl
The router is the internet-facing box. It runs **Dropbear**, not OpenSSH, so the settings live in UCI:
```
ssh beryl                                   # command's key already added; Host beryl in ~/.ssh/config
uci show dropbear
uci set dropbear.@dropbear[0].PasswordAuth='off'
uci set dropbear.@dropbear[0].RootPasswordAuth='off'
uci commit dropbear
/etc/init.d/dropbear restart
uci show dropbear | grep -i auth            # both 'off'
```
Second terminal: `ssh beryl` logs in with the key · `ssh -o PubkeyAuthentication=no beryl` → refused.
Rollback (never needed): the same two settings back to `'on'` from the open session; the GL.iNet web admin isn't affected.

**Key-only SSH now on:** t640-mon, pbs, pve-node1, wazuh, Beryl. Hermes left as it is (decision, SESSION-65); only `ADMINS`
can reach its port 22.

**To re-check after any GL.iNet firmware upgrade:** the key (`/etc/dropbear/authorized_keys`), these two settings, and snmpd
(upgrades dropped snmpd in SESSION-57).

---

## 2. PBS retention: my sizing was wrong
### 2.1 What I'd recommended vs what happened
| | Recommended | Reality |
|---|---|---|
| Retention (SESSION-61) | keep-last 3 · daily 7 · weekly 4 · monthly 3 | Up to ~14 snapshots per VM before levelling off |
| Nightly growth (SESSION-63) | "about 1–3 GB, settles at 50–65%" | **~7 GB/night**, **70% full** on 11-26/27 |

**Why:** I used standard retention numbers without sizing them for a 97 GB datastore on a 128 GB system disk, and predicted a
plateau from one day of data. A full datastore here would also fill PBS's own root filesystem.

### 2.2 Measuring instead of guessing (11-27)
**Proxmox → Task History → 00:30 backup job:**
| VM | Changed blocks last night | Sent | Reused |
|---|---|---|---|
| 102 wazuh | **9.7 GiB** of 60 | 9.65 GiB | 84% |
| 101 hermes | **7.5 GiB** of 92 | — | — |

Both drive the growth, Wazuh slightly more: its indexer keeps rewriting its data files, so unchanged logs still look new to the
backup.

**Garbage collection log:** original data 1.039 TiB, on disk **63.57 GiB**, deduplication factor **16.74**.

### 2.3 The correction
Prune job → Edit → **keep-last 3 · daily 5 · weekly 2 · monthly 1** → Run now (10:53, OK). At most ~7 snapshots per VM.

A manual GC right after showed **Removed 0 B**, which is expected: GC only deletes chunks nothing has touched for **more than
24 hours**, and the 00:00 GC had just touched every chunk the pruned snapshots used. Space comes back over the next one or two
nightly GCs.

**If it's still above ~75% after that:** Wazuh gets its own PBS namespace with shorter retention (it's rebuildable), and/or Wazuh
deletes its own indices older than 30 days.

### 2.4 Also in the same log
```
ERROR: unable to freeze guest fs - failed to open /srv/storage: Permission denied
```
Known Hermes issue: the backup still completes, but crash-consistent rather than frozen. Left as is.

---

## 3. First alert triage on the firewall's Wazuh agent
After SESSION-65, t655-fw sent 12 **"Host-based anomaly detection event (rootcheck)"** alerts (rule 510, level 7) from three scans:
```
Files hidden inside directory '/boot/efi'. Link count does not match number of files (3,1).
```
| Question | Answer |
|---|---|
| What does rootcheck test? | On Linux filesystems a directory's link count = subdirectories + 2; a mismatch can mean a rootkit hiding files |
| Why is this one wrong? | `/boot/efi` is the **EFI partition, a FAT filesystem**. FAT doesn't keep link counts that way, so it never matches |
| Verdict | **False positive.** No files are hidden |

Tuning planned, not applied yet (parked): confirm all 12 hits are this message (`data.title` column), then a local rule on the
manager (level 0, `if_sid` 510, matching only this text) so every other rootcheck finding keeps alerting.
**Rule: read before you silence.**

---

## 4. Catch-up: things done in side chats
### 4.1 Printing (Canon MG3620 on USB to t640-mon, CUPS; since SESSION-55)
| Client | How it prints |
|---|---|
| Windows | `http://192.168.8.24:631/printers/MG3620`, generic driver |
| Old Mint | `-m everywhere` failed with "Filter failed" → queue recreated as **raw** (`lpadmin -p MG3620 -E -v ipp://192.168.8.24:631/printers/MG3620 -m raw`): the server's Gutenprint does the rendering |
| testkit | Prints only when on the home Wi-Fi (via t640-mon's address). **No firewall hole** from the lab |

- A mystery queue `Canon_MG3600_series_USB` appeared: **cups-browsed** auto-creates queues from announced printers (here,
  announced by **ipp-usb** on localhost). `sudo systemctl disable --now cups-browsed` → it vanished. Only `MG3620` remains.
- `scanimage -L` sees the scanner three ways (`pixma:` backend, plus `escl:`/`airscan:` from ipp-usb on 127.0.0.1).
- Open: one **extra blank page** after every job, also when printing directly on t640-mon → server/driver side (Gutenprint
  suspected; defaults Duplex None / Letter are fine).

**Lesson: with a CUPS server that has the real driver, clients send raw. Client-side conversion is where it broke.**

### 4.2 Hardware
- **Mintstation (the old Mint laptop):** RAM **4 → 6 GB** with a 2 GB DDR3L stick from a dead 2012 MacBook Pro (both slots seen at
  1600 MT/s by `dmidecode`), and zram **256 MiB → 2.8 GiB** (`/etc/default/zramswap`: `ALGO=lz4`, `PERCENT=50`, `PRIORITY=100`;
  disk swap kept as fallback). Future lab target; its drive gets `nwipe` before reuse.
- **MacBook Pro parts identified:** 500 GB 2.5" SATA HDD (2015) and a second 2 GB DDR3L stick (spare).
- **command:** no M.2 socket on its board: an NVMe needs HP's SSD daughterboard, cable and bracket. The spare 256 GB NVMe is
  set aside for it.
- **PBS's t640** has one storage slot (the other M.2 slot is a short E-key Wi-Fi slot), so the NVMe can't go in beside its SSD.
- **README hardware table** got a RAM column (SESSION-65 zip).

---

## 5. State at end of session
| | |
|---|---|
| Key-only SSH | t640-mon, pbs, pve-node1, wazuh, **Beryl** · Hermes as is |
| PBS | Retention 3/5/2/1, measured ~17 GiB of changed blocks a night (Wazuh 9.7 + Hermes 7.5) |
| Wazuh | 7 agents; first false positive triaged |

## 6. Lessons learned
- **Size retention from measured nightly change × snapshots kept, against the real datastore.** Defaults sized me into 70%.
- **One day of data predicts nothing.** Measure a week.
- **GC frees nothing for 24 hours after a prune.** "Removed 0 B" right away is normal.
- **Read before you silence:** a level-7 "hidden files" alert turned out to be a FAT partition.
- **Embedded systems keep SSH settings somewhere else** (Dropbear/UCI), and firmware upgrades can undo them.
- **Write down side-chat work.** A repo that misses what happened is a worse portfolio.

## 7. Next
1. Check PBS usage and GC "Removed Data" after the weekend.
2. Management VLAN "before" scans from Kali on the home Wi-Fi.
3. SSD day for pve-node1: second VM storage, restore tests, LibreNMS 2FA.
4. UPS.

# SESSION 73: first real outside attack triaged, the IP in my phone alerts, the 02:00 backup moved off the root disk
**Date:** 2026-12-16 09:44 → 2026-12-17 06:01 CST (overnight shift, in pieces) · **Status: complete**
**Machines touched:** wazuh, hermes, pve-node1
**Identifiers:** MACs, serials and secrets stay out of this repo (`xxxx`). The bot token and chat ID are placeholders.

**Continuity:** follows `SESSION-72`. Wazuh had just been tuned: real visitor IPs behind the Cloudflare tunnel and level 10+
alerts to my phone. The first night after that, both paid off: a real scan against my websites, then a backup failure
that three separate alerts described from three different angles.

---

## 1. A secrets scan against my websites (2026-12-16)

### Detection
**09:44:45:** Wazuh **rule 31151 (level 10)**, "Multiple web server 400 error codes from same source ip", on hermes.
My phone got a burst of identical Telegram messages (one per alert).

Before SESSION-72, this rule fired 448 times and every one was fake: the Cloudflare tunnel hands every visitor to Apache
from `127.0.0.1`, so all visitors looked like one IP. I fixed that at the source (`RemoteIPHeader CF-Connecting-IP`), and rule
100101 still silences `127.0.0.1`. So an alert that got through meant **one real outside address**.

### Who and what (wazuh VM, root)
```
jq -r 'select(.rule.id=="31151" or .rule.id=="31101") | "\(.timestamp) \(.data.srcip) \(.data.url)"' /var/ossec/logs/alerts/alerts.json | tail -30
```
```
2026-12-16T09:44:45.572-0600 34.178.116.212 /secrets.env
2026-12-16T09:44:45.574-0600 34.178.116.212 /secrets.ts
2026-12-16T09:44:45.578-0600 34.178.116.212 /.envrc
2026-12-16T09:44:45.585-0600 34.178.116.212 /supabase/.env
2026-12-16T09:44:45.593-0600 34.178.116.212 /run/secrets/kubernetes.io/serviceaccount/token
2026-12-16T09:44:45.597-0600 34.178.116.212 /.gnupg/secring.gpg
2026-12-16T09:44:45.614-0600 34.178.116.212 /.config/stripe/config.toml
2026-12-16T09:44:45.626-0600 34.178.116.212 /.sendgrid/credentials
…
2026-12-16T10:02:21.333-0600 2a03:2880:18ff:4d:: /
```
- **One IP, ~30 credential files in ~60 ms.** No person types that fast: it's a wordlist sprayed across the internet,
  looking for anyone who left keys in a web folder (`.env` files, Kubernetes tokens, Stripe/SendGrid/Okta configs).
- `34.178.116.212` is in Google Cloud's address range: a rented VM.
- `2a03:2880:…` at 10:02 is Meta's link-preview crawler fetching `/`. Harmless.

### Did anything get served? (hermes)
The question that matters is not "was I scanned" but "what did the server hand out".
```
sudo grep 34.178.116.212 /var/log/httpd/access_log | awk '{print $9}' | sort | uniq -c
```
```
      2 200
      4 403
    700 404
```
`$9` is the status code in Apache's log. 700 misses and 4 forbidden are fine. The two 200s needed a look:
```
sudo grep 34.178.116.212 /var/log/httpd/access_log | awk '$9==200 {print $4, $7, $10}'
```
```
[16/Dec/2026:09:44:35 / 11442
[16/Dec/2026:09:44:36 /static/workbench-v1/app.js 3216
```
The homepage and the script it loads, both public anyway. The bot loaded my homepage, read its JavaScript, then sprayed
the wordlist.

Three more checks to be sure:
```
sudo grep -Ri "DocumentRoot" /etc/httpd/                      # both sites serve from under /var/www
sudo find /var/www -name ".env*" -o -name "*secret*" -o -name "config.toml" 2>/dev/null     # nothing
sudo grep -Eio "sk_live[^\"']*|api[_-]?key[^,]{0,40}|secret[^,]{0,40}|bearer [a-z0-9._-]+" <path to app.js>   # nothing
```
- No secret files anywhere Apache serves from. My old archives had already been moved outside the web folder
  (`99-retired-public-backups.conf`), which is exactly why the backup-style paths got 404s.
- Scanners fetch JavaScript because people hardcode API keys in front-end code. Mine has none.

### Verdict
**True positive, no impact.** ~706 requests, 0 sensitive files served, no secrets in public code.
| | |
|---|---|
| MITRE ATT&CK | **T1595.003** Wordlist Scanning, aimed at **T1552.001** Credentials in Files |
| Alert to phone | under 1 minute |
| Triage | ~25 minutes |
| Proof SESSION-72 worked | 448 fake alerts from `127.0.0.1` before the fix → one real incident after |

Blocking `34.178.116.212` would be whack-a-mole: the next scan comes from another rented VM. And my firewall can't block
it at all: the Cloudflare tunnel connects **outbound** from Hermes, so the visitor never crosses OPNsense inbound. The place to
block this pattern is Cloudflare's edge (a WAF rule on paths like `.env`, `secrets`, `/.git`).

---

## 2. Why my phone didn't show the attacker's IP

The alert said *what* happened but not *who*. I had to open a terminal to find the IP.

The script that sends Wazuh alerts to Telegram (written in SESSION-72) only read two parts of the alert:
```
Wazuh L10 on hermes                                ← agent.name + rule.level
Multiple web server 400 error codes from same…     ← rule.description
rule 31151 | 2026-12-16T09:44:45                   ← rule.id + timestamp
```
The IP was in every alert Wazuh hands the script, under `data.srcip` (that's where `jq` found it). The script just never
put it in the message.

### The fix (wazuh VM, root)
```
cp /var/ossec/integrations/custom-telegram.py /root/custom-telegram.py.bak.2026-12-17
nano /var/ossec/integrations/custom-telegram.py
```
Three lines added between building the text and sending it:
```python
d = alert.get("data", {})
if d.get("srcip"): text += f"\nsrc: {d['srcip']}"
if d.get("url"): text += f"\npath: {d['url']}"
```
- The script already uses the name `url` for the Telegram address, so the new code reads the alert's `url` field
  without creating a variable with that name.
- The `if` checks mean alerts with no IP (disk, CVEs, agents) look exactly as before.

### Proved
```
/var/ossec/framework/python/bin/python3 -m py_compile /var/ossec/integrations/custom-telegram.py && echo OK
jq -c 'select(.rule.id=="31151")' /var/ossec/logs/alerts/alerts.json | tail -1 > /tmp/test-alert.json
CHAT=$(grep -oP '(?<=<api_key>)[^<]+' /var/ossec/etc/ossec.conf | head -1)
URL=$(grep -oP '(?<=<hook_url>)[^<]+' /var/ossec/etc/ossec.conf | head -1)
/var/ossec/framework/python/bin/python3 /var/ossec/integrations/custom-telegram.py /tmp/test-alert.json "$CHAT" "$URL"
unset CHAT URL
```
- Same Python that Wazuh uses (`/var/ossec/framework/python/bin/python3`), so the test matches the real thing.
- Secrets go straight from `ossec.conf` into variables: never on screen, never in history.
- **The test message arrived with `src:` and `path:` lines.** No restart: Wazuh runs the script fresh for every alert.

---

## 3. Three alerts, one backup failure (2026-12-17)

### What my phone showed
```
02:05  LibreNMS   pve-node1: Space on / is ≥ 90% (warning)
02:06  Proxmox    vzdump backup status: backup failed (error)
02:10  LibreNMS   pve-node1: recovered
```
Read as one timeline, they're one event:
```
02:00  vzdump → local (VM 101 hermes) starts writing to pve-node1's root disk
02:05  root disk crosses 90%
02:06  disk full → backup fails → vzdump deletes its half-written file
02:10  space comes back
```

### The numbers (pve-node1)
```
df -h /
ls -lh /var/lib/vz/dump/
grep -iE "error|space" /var/log/vzdump/qemu-101.log | tail -5
```
```
/dev/mapper/pve-root   68G   40G   25G  62% /
-rw-r--r-- 1 root root  30G Dec 16 02:06 vzdump-qemu-101-2026_12_16-02_00_03.vma.zst
ERROR: unable to freeze guest fs - failed to open /srv/storage: Permission denied
ERROR: vma_queue_write: write error - Broken pipe
ERROR: Backup of VM 101 failed - vma_queue_write: write error - Broken pipe
```
| | |
|---|---|
| Free on the root disk before the run | 25 GB |
| Last night's dump (kept until the new one succeeds) | 30 GB |
| Tonight's dump needed | ~30 GB |

- **`Broken pipe` is the failure.** The disk filled mid-write and the writer died.
- **The freeze error is not the cause.** It's an old open item (SESSION-59). The backup carries on without the freeze;
  the copy is crash-consistent, not application-consistent.
- Same failure as SESSION-59/61, just bigger: Hermes's dump grew **18 → 30 GB** since November. Keep-last 1 still needs
  room for **two** dumps while the new one is written, and a 68 GB root disk can't hold 60 GB of dumps plus the OS.
- **Unaffected:** the 00:30 backup to the Proxmox Backup Server (it writes to `pbs-hdd`). The 03:30 R2 upload sent the
  Dec 16 dump, so the offsite copy was a day old. Nothing lost.

### The fix: give the 02:00 job its own disk space
The second NVMe (`ssd500`, SESSION-69) had 410 GB free. But it's an **LVM-thin** pool, and that kind of storage only holds
VM disks; Proxmox can't write backups to it. Backups need a normal folder (`dir` storage). So I carved a slice out of the
pool and made it a normal filesystem:
```
ssd500 thin pool (410 GB free)
  └─ 100 GB thin volume "dumps" → ext4 → mounted at /mnt/dumps → Proxmox storage "dumps" (backups)
       └─ the 02:00 job writes here · the R2 script reads from here
```

**Build it (pve-node1, root).** Safe to do any time: nothing points at it yet.
```
grep -A5 "lvmthin: ssd500" /etc/pve/storage.cfg          # volume group ssd500, pool ssd500
lvcreate -V 100G -T ssd500/ssd500 -n dumps               # Logical volume "dumps" created.
mkfs.ext4 -L dumps /dev/ssd500/dumps
mkdir -p /mnt/dumps
cp /etc/fstab /etc/fstab.bak-2026-12-17
echo '/dev/ssd500/dumps /mnt/dumps ext4 defaults,nofail 0 2' >> /etc/fstab
systemctl daemon-reload
mount -a
df -h /mnt/dumps                                          # 98G, mounted
pvesm add dir dumps --path /mnt/dumps --content backup --is_mountpoint yes --prune-backups keep-last=1
pvesm status | grep dumps                                 # dumps  dir  active
systemctl is-enabled fstrim.timer                         # enabled
```
| Piece | Why |
|---|---|
| `-V 100G -T ssd500/ssd500` | A thin volume: it only uses pool space as data is written |
| `>>` (two arrows) | Adds a line to fstab. One arrow would replace the whole file, hence the backup first |
| `nofail` | The host still boots if this volume is ever missing |
| **`--is_mountpoint yes`** | If `/mnt/dumps` isn't mounted, Proxmox refuses to write instead of quietly filling the root disk underneath the empty folder: the exact problem I was fixing |
| `fstrim.timer` enabled | Deleted dumps give their space back to the thin pool |

**Switch over: only after the 03:30 R2 upload had finished** (it was reading the old dump):
```
pgrep -af backup-to-r2                                    # no output = finished
grep -n "dump" /root/backup-to-r2.sh                      # line 2: ls -t /var/lib/vz/dump/*.vma.zst
cp /root/backup-to-r2.sh /root/backup-to-r2.sh.bak.2026-12-17
sed -i 's#/var/lib/vz/dump/#/mnt/dumps/dump/#' /root/backup-to-r2.sh
grep -n "dump" /root/backup-to-r2.sh                      # line 2: ls -t /mnt/dumps/dump/*.vma.zst
```
The R2 script had the old folder hard-coded. Moving the job without this line would have silently frozen my offsite copy
on the last dump left in the old folder.

Then **Datacenter → Backup → the 02:00 job → Edit → Storage: `dumps`**. The 00:30 job stayed as it was.

### Proved
**Run now** at 05:54. Mid-run, the folder shows a `.tmp` folder and a growing `.vma.dat`; vzdump renames them at the end.
```
ls -lh /mnt/dumps/dump/
```
```
-rw-r--r-- 1 root root 8.9K Dec 17 06:01 vzdump-qemu-101-2026_12_17-05_54_42.log
-rw-r--r-- 1 root root  32G Dec 17 06:01 vzdump-qemu-101-2026_12_17-05_54_42.vma.zst
-rw-r--r-- 1 root root    6 Dec 17 06:01 vzdump-qemu-101-2026_12_17-05_54_42.vma.zst.notes
```
**Only after that passed**, the old dump came off the root disk:
```
rm -i /var/lib/vz/dump/vzdump-qemu-101-2026_12_16-02_00_03.*
df -h /
```
```
/dev/mapper/pve-root   68G  9.8G   55G  16% /
```

### Before and after
| | Before | After |
|---|---|---|
| pve-node1 root disk | 62% (25 GB free) | **16% (55 GB free)** |
| Where the 02:00 dump lives | root disk (`local`) | **`dumps` on the second NVMe** |
| Room for old + new dump during a run | 25 GB vs ~60 GB needed ❌ | 93 GB vs ~64 GB needed ✅ |

**Backups now:**
| Time | Job | Lands on |
|---|---|---|
| 00:30 | Hermes + Wazuh → Proxmox Backup Server | `pbs-hdd` (the t640's HDD) |
| 02:00 | Hermes, keep-last 1 | **`dumps`** (second NVMe in pve-node1) |
| 03:30 | `backup-to-r2.sh` → Cloudflare R2 | reads `/mnt/dumps/dump/` |

---

## 4. Lessons
- **Read the alerts as one timeline.** A disk warning, a backup failure and a recovery five minutes apart were one cause.
- **Keep-last 1 still needs room for two copies** while the new one is being written.
- **LVM-thin storage can't hold backups.** Carve a thin volume, format it, add it as a folder (`dir`) storage.
- **`--is_mountpoint yes` on any backup folder that lives on a mount.** An unmounted folder quietly becomes the root disk.
- **Check what reads a job's output before moving the job.** The R2 script had the old path hard-coded.
- **Don't delete the old copy until the new one is proven.**
- **"Was I scanned?" matters less than "what did the server hand out?"** The status codes answered it in one command.
- **"Same source IP" is only as good as the IP in the log.** Fixing the source turned 448 fake alerts into one real incident.
- **Put what I need to triage into the alert itself.** The IP was always in the data; it just wasn't in the message.
- **Traffic through a tunnel never reaches the firewall inbound.** Block scanners by pattern at the edge, not by IP.

## 5. Status
| Check | Result |
|---|---|
| Scan triaged: nothing sensitive served, no secrets in public code | ✅ |
| Telegram alerts show source IP and path | ✅ tested with a real 31151 alert |
| 02:00 backup off the root disk, with room to grow | ✅ manual run, 32 GB on `dumps` |
| R2 script points at the new folder | ✅ |
| Root disk | ✅ 62% → 16% |

The first scheduled run on the new path is the night of 2026-12-17 → 18 (02:00 dump, 03:30 upload).

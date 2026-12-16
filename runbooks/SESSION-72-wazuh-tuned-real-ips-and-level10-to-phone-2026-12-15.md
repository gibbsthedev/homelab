# SESSION 72: Wazuh tuned: 231k alerts measured, three custom rules, real visitor IPs, level 10+ to my phone
**Date:** 2026-12-12 10:56 → 2026-12-16 09:01 CST (in pieces) · **Status: complete**
**Machines touched:** wazuh, hermes, t640-mon, pbs, Windows laptop, pve-node1 (read only), command
**Identifiers:** MACs, serials and secrets stay out of this repo (`xxxx`). The bot token and chat ID are placeholders.

**Continuity:** follows `SESSION-71`. Wazuh had been live since `SESSION-59` with 7 agents, but I had never looked at what
it was actually telling me. It felt like it wasn't worth running. Goal: make every alert mean something, understand why each one
fires, and get the serious ones to my phone.

---

## 0. How an alert is made (and the three places to tune it)
```
Agent collects ──► Decoder pulls out fields ──► Rules give a rule ID + level 0–15 ──► stored / phone
   (Tune #1:                                    (Tune #2: my own rules            (Tune #3: only level 10+
    turn a check off)                            in local_rules.xml)               goes to Telegram)
```
| Level | Meaning |
|---|---|
| 0–2 | Thrown away. Level 0 = silence |
| 3–9 | Stored as an alert, looked at when investigating |
| 10–15 | Something is wrong: should reach me |

Method for every noisy rule: **measure → read the raw log → decide (keep / fix the source / silence) → write the rule → test.**

## 1. Measure first
Alerts are kept as one JSON line each, one file per day: `/var/ossec/logs/alerts/2026/Dec/ossec-alerts-DD.json.gz`
(plus a `.log` text copy and a `.sum` checksum of each day's file, so editing an old alert would be detectable).
Today's file isn't zipped yet.

```
sudo -i
cd /var/ossec/logs/alerts/2026/Dec
zcat *.json.gz | jq -r '"\(.rule.level) | \(.rule.id) | \(.rule.description)"' | sort | uniq -c | sort -rn | head -15
zcat *.json.gz | jq -r '.agent.name' | sort | uniq -c | sort -rn
```
`sort | uniq -c | sort -rn` = stack identical lines, count them, biggest first.

**Dec 1–11: about 231,000 alerts.**
| Agent | Alerts |
|---|---|
| pbs | 155,784 |
| hermes | 68,034 |
| t640-mon | 2,481 |
| windows | 2,287 |
| command | 1,353 |
| pve-node1 | 1,084 |
| wazuh | 465 |
| t655-fw | 100 |

Two machines made 97% of it. Opening the dashboard, I'd have seen nothing else.

### First mistake: the glob
```
sudo zcat /var/ossec/logs/alerts/2026/Dec/ossec-alerts-0[1-6].json.gz | …
gzip: …/ossec-alerts-0[1-6].json.gz: No such file or directory
```
The files existed. My shell expands `0[1-6]` **before** `sudo` runs, as my normal user, who can't read `/var/ossec`.
The shell couldn't list the folder, so it passed the pattern on literally. Fix: let root expand it (`sudo -i`, or
`sudo bash -c '…'`). Also: `sudo -i` starts in `/root` (the `~` in the prompt), not the folder you were in.

---

## 2. pbs: 155,612 × "File system full" (rule 1007, level 7)
```
for f in *.json.gz *.json; do echo "$f $(zgrep -c '"id":"1007"' $f)"; done
zcat *.json.gz | jq -r 'select(.rule.id=="1007") | .full_log' | tail -3
```
| Day | Alerts |
|---|---|
| Dec 1 | 0 |
| **Dec 2** | **154,073** |
| Dec 3 | 1,539 (last at 06:07) |
| Dec 4–12 | 0 |

```
pbs proxmox-backup-proxy[676]: rrd::update_value 'datastore/homelab/write_ios' failed - No space left on device (os error 28)
```
Dec 2 is the day PBS's system disk filled (`SESSION-68`). The backup proxy updates dozens of graph statistics every few
seconds; every write failed and logged a line. One problem × dozens of stats × every few seconds = 154,000 alerts.

**Verdict: true positive, not noise.** The rule caught something real, and it went quiet once the problem was fixed. What it
shows is alert fatigue: a real problem repeated 154,000 times stops being read. **Decision: keep rule 1007.**
A huge count can be one problem repeating; volume is not severity.

---

## 3. hermes: every web visitor was 127.0.0.1
```
zcat *.json.gz | jq -r 'select(.agent.name=="hermes") | "\(.rule.id) \(.rule.groups|join(","))"' | sort | uniq -c | sort -rn | head -10
zcat *.json.gz | jq -r 'select(.rule.id=="31101") | .data.srcip' | sort | uniq -c | sort -rn | head -5
```
| Rule | Level | Count | What |
|---|---|---|---|
| 23502 | 3 | 61,065 | Vulnerability detector (§4) |
| 31101 | 5 | 5,897 | Web server 400 error |
| 31151 | **10** | 393 | **Multiple 400 errors from the same source IP** |
| 31516 | 6 | 262 | Suspicious URL access |
| 30305 | 5 | 90 | Apache: forbidden file or directory |

Source IPs of the 400s: **5,897 × `127.0.0.1`**, 1 × `192.168.8.213`.

```
Visitor (any IP) → Cloudflare → tunnel → cloudflared ON hermes → Apache
                                                 └── connects from localhost
```
cloudflared runs on Hermes and hands every request to Apache from the same machine, so Apache logged every visitor as
`127.0.0.1`. Two consequences:
1. **Rule 31151 was a false positive by design.** It's meant to catch one scanner; here all visitors shared one address,
   so normal traffic added up. 393 level-10 alerts, my highest-level alerts of the month, meaning nothing.
2. **I couldn't see who was attacking.** A real scanner would also have been `127.0.0.1`.

### The fix: log the real IP (fix the data, not the rule)
Cloudflare puts the visitor's address in the `CF-Connecting-IP` header. Apache's `mod_remoteip` can use it.

On **hermes**:
```
httpd -M 2>/dev/null | grep remoteip          # remoteip_module (shared): already loaded
sudo nano /etc/httpd/conf.d/remoteip.conf
```
```
RemoteIPHeader CF-Connecting-IP
RemoteIPInternalProxy 127.0.0.1 ::1
```
The second line matters: only believe that header **when the request comes from localhost** (cloudflared). Without it,
anyone who reached Apache directly could write any IP they liked into my logs.

```
sudo cp /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak.2026-12-13
sudo nano /etc/httpd/conf/httpd.conf          # `combined` LogFormat: %h → %a
grep 'combined$' /etc/httpd/conf/httpd.conf
    LogFormat "%a %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
sudo apachectl configtest                     # Syntax OK
sudo systemctl reload httpd                   # reload: no dropped connections
```
`%h` = whoever connected (always cloudflared). `%a` = the client address after `mod_remoteip`.

**Proved:**
```
sudo tail -3 /var/log/httpd/access_log
2605:xxxx:… - - [14/Dec/2026:10:23:02 -0600] "GET /static/workbench-v1/refinements.css HTTP/1.1" 304 - "https://richgibbs.dev/" …
```
A real public address instead of `127.0.0.1`. Rule 31151 now does its real job.

While the fix was pending I added a stopgap on the manager (§6, rule 100101): silence 31151 **only when the source is
`127.0.0.1`**. It now matches nothing, so it retired itself without being removed.

---

## 4. 61,000 "solved" CVEs (rule 23502, level 3)
Grouping by description had hidden these: every alert names a different CVE, so each line counted 1 and never reached the
top 15. Grouping by **rule ID** found them.

```
zcat *.json.gz | jq -r 'select(.rule.id=="23502") | "\(.rule.level) | \(.rule.description)"' | head -5
3 | The CVE-2026-… that affected Google Chrome was solved due to an update in the agent or feed.
```
| Day | Count |
|---|---|
| Dec 4 | 1 |
| **Dec 5** | **61,269** |
| Dec 8 | 858 |
| Dec 10 | 276 |
| other days | 0 |

This is **good news** ("a hole we reported is gone"), and it comes in bursts when the CVE feed or the packages change. The
current list of open holes lives in the Vulnerability Detection dashboard, not in the alert stream.
**Decision: silence it (rule 100100).**

---

## 5. What would reach my phone? The level 10+ tier
```
zcat *.json.gz | jq -r 'select(.rule.level>=10) | "\(.rule.level) | \(.rule.id) | \(.agent.name)"' | sort | uniq -c | sort -rn
```
(The first try grouped by description and filled up with one-off CVE lines again: the same trap twice.)

| Count | Level | Rule | Agent | Verdict |
|---|---|---|---|---|
| 448 | 10 | 31151 | hermes | Fake (tunnel IP), fixed at the source (§3) |
| 154 | 10 | 23505 | t640-mon | High CVEs |
| 26 | 13 | 23506 | t640-mon | Critical CVEs: 22 kernel, 4 `libcgi-pm-perl` |
| 1 | 12 | 204 | windows | Agent buffer flooded |
| 1 | 10 | 61110 | windows | Multiple System errors |
| 1 | 11 | 521 | command | "Possible kernel level rootkit" |
| 2 | 10 | 5404 | wazuh, t640-mon | Three failed sudo attempts |

### t640-mon's critical CVEs: nothing to patch yet
```
uname -r                                       # 6.12.117+deb13-amd64
sudo apt update                                # All packages are up to date.
```
(`apt list --upgradable` alone reads the local package list; run `apt update` first or "nothing" means nothing.)

Wazuh records **why** each CVE applies:
```
zcat *.json.gz | jq -r 'select(.rule.id=="23506" or .rule.id=="23505") | "\(.data.vulnerability.package.name) | \(.data.vulnerability.package.condition)"' | sort | uniq -c | sort -rn
    157 linux-image-amd64 | Package default status
     11 libcgi-pm-perl | Package default status
      2 imagemagick | Package default status
      …
```
**"Package default status" = no fixed version exists.** Debian knows about these and hasn't shipped a patch (the same
finding as `SESSION-71`). A phone alert should mean "act now", and there is no action here. But I still want to know the day
a fix ships.

**Decision: rule 100102.** High/critical CVEs with no fix drop to level 7 (stored, visible, off the phone). When Debian
releases a fix, Wazuh changes the condition to "Package less than X", my rule stops matching, the alert goes back to level 13,
and **the phone pings exactly when there's a patch to install.**

### The one-offs: read each in full
```
zcat *.json.gz | jq -r 'select(.rule.id=="204" or .rule.id=="521" or .rule.id=="61110" or .rule.id=="5404") | "\(.timestamp) | \(.agent.name) | \(.rule.id) | \(.rule.description)\n   \(.full_log[0:300])\n"'
```
| Alert | Verdict |
|---|---|
| **5404** ×2, failed sudo | **Me.** 12-12 10:53, minutes before I ran `apt install jq`; 12-05 08:44 during `apt update`. Keep: if it fires when I'm not typing, someone is guessing passwords |
| **521** "rootkit" on command, 12-04 23:15 | **A race.** rootcheck compares the process list two ways; a process that starts or exits between the checks looks "hidden". Once is normal; the same PID again and again would be real. Keep |
| **61110 → 204** on windows, 12-04 14:05–14:06 | A burst of Windows System errors, then the agent's send buffer overflowed a minute later. Same afternoon I was building the Hyper-V lab on that laptop |

**Time zones:** the 5404 line inside the log says `14:44`, Wazuh says `08:44`. The servers log in UTC, Wazuh shows CST.
Mixed time zones are an easy way to put a timeline in the wrong order.

---

## 6. My rules
Everything goes in `/var/ossec/etc/rules/local_rules.xml` (Wazuh updates never overwrite it). IDs from 100000 up are mine.
A rule with `<if_sid>` becomes a **child** of that built-in rule, and the child's level wins.

```
<group name="local,vulnerability-detector,">
  <rule id="100100" level="0">
    <if_sid>23502</if_sid>
    <description>Silenced: CVE marked solved. Current state is in Vulnerability Detection.</description>
  </rule>
</group>
<group name="local,web,">
  <rule id="100101" level="0">
    <if_sid>31151</if_sid>
    <srcip>127.0.0.1</srcip>
    <description>Silenced: tunnel traffic all looks like 127.0.0.1</description>
  </rule>
</group>
<group name="local,vulnerability-detector,">
  <rule id="100102" level="7">
    <if_sid>23505,23506</if_sid>
    <field name="vulnerability.package.condition">Package default status</field>
    <description>No fix available yet: $(vulnerability.cve) in $(vulnerability.package.name)</description>
  </rule>
</group>
```
| Rule | Does | Why |
|---|---|---|
| 100100 | "CVE solved" → silent | Good-news bursts of 61k; current state is on the dashboard |
| 100101 | 31151 from `127.0.0.1` → silent | Stopgap for the tunnel; retired itself once real IPs were logged |
| 100102 | Unfixable high/critical CVE → level 7 | No action possible; returns to level 13 when a fix ships |

Every change, the same loop:
```
cp /var/ossec/etc/rules/local_rules.xml /root/local_rules.xml.bak.<date>   # backup first (SESSION-65 lesson)
nano /var/ossec/etc/rules/local_rules.xml
/var/ossec/bin/wazuh-analysisd -t        # check the rules without restarting
systemctl restart wazuh-manager
systemctl is-active wazuh-manager        # active
```
`-t` printing only `INFO: Rule tree threshold … 25% of 7941 MiB` is a pass; a mistake says `ERROR`/`CRITICAL` with a line number.

---

## 7. Level 10+ to Telegram
Wazuh's integrator runs a script for every alert at or above a chosen level. Same alerts bot as LibreNMS and the Suricata
watcher.

On **wazuh**, as root:
```
cd /var/ossec/integrations
cp slack custom-telegram          # `slack` is a small launcher that runs the .py with the same name
nano custom-telegram.py
```
```
import sys, json, requests

alert = json.load(open(sys.argv[1]))
chat_id = sys.argv[2]
url = sys.argv[3]

r = alert.get("rule", {})
a = alert.get("agent", {})
text = (f"Wazuh L{r.get('level')} on {a.get('name')}\n"
        f"{r.get('description')}\n"
        f"rule {r.get('id')} | {alert.get('timestamp','')[:19]}")

requests.post(url, data={"chat_id": chat_id, "text": text}, timeout=10)
```
```
chown root:wazuh custom-telegram custom-telegram.py
chmod 750 custom-telegram custom-telegram.py
cp /var/ossec/etc/ossec.conf /root/ossec.conf.bak.2026-12-14
```
In `ossec.conf`, above `</ossec_config>`:
```
<integration>
  <name>custom-telegram</name>
  <hook_url>https://api.telegram.org/bot<TOKEN>/sendMessage</hook_url>
  <api_key><CHAT_ID></api_key>
  <level>10</level>
  <alert_format>json</alert_format>
</integration>
```
`api_key` is just argument 2 for the script (the field name comes from the Slack integration). `ossec.log` confirmed it:
`wazuh-integratord: INFO: Enabling integration for: 'custom-telegram'.`

### Debugging: Telegram said 404
| Step | Result | Meaning |
|---|---|---|
| curl with the token typed in | `404 Not Found` | |
| From my notes (`SESSION-50`) | A **wrong** token gives **401** | 404 means the URL itself is broken |
| Loaded the env file and ran curl in separate steps | `$TOKEN` was empty | URL became `…/bot/getMe` → 404 |
| One-line test on t640-mon, everything in the same shell | `"ok":true` | The saved values are good |
| One-line test on wazuh reading the URL and chat ID **out of `ossec.conf`** | `"ok":true` | The config Wazuh uses is right |

```
# t640-mon, as root: prove the saved values work
bash -c '. /etc/ids-telegram.env; echo "len ${#TOKEN}"; curl -s "https://api.telegram.org/bot$TOKEN/sendMessage" -d chat_id=$CHAT -d text=test; echo'
# wazuh, as root: test exactly what Wazuh will use
bash -c 'U=$(grep -oP "(?<=<hook_url>).*(?=</hook_url>)" /var/ossec/etc/ossec.conf); C=$(grep -oP "(?<=<api_key>).*(?=</api_key>)" /var/ossec/etc/ossec.conf); curl -s "$U" -d chat_id=$C -d text=from-wazuh; echo'
```
`${#TOKEN}` prints the length only, so a check can be shared without showing the secret. The values were copy-pasted from
`/etc/ids-telegram.env`, not retyped.

### The real test
On **wazuh**, as my normal user: `sudo -k`, `sudo ls`, three wrong passwords.
📱 **"Wazuh L10 on wazuh / Three failed attempts to run sudo / rule 5404"**: the whole chain, log line to phone.

---

## 8. Before and after
| Before | After |
|---|---|
| ~231k alerts in 11 days, almost all from 2 problems | Bursts silenced; a real-but-fixed problem kept as history |
| Every web visitor = `127.0.0.1` | Real visitor IPs logged; scanner detection works |
| Hundreds of level 10–13 alerts with nothing to do | Unfixable CVEs stored at level 7; return to 13 when a fix ships |
| Nothing reached me | Level 10+ on my phone, tested end to end |

## 9. Lessons
- **Measure before tuning.** I would not have guessed the top three causes.
- **Group by rule ID, not description.** Descriptions with a CVE number in them hid 61,000 alerts, twice.
- **A huge count isn't a big problem.** 154,000 alerts were one full disk, logging every few seconds.
- **Not every noisy alert is a false positive.** Rule 1007 was right. The fix was the disk, not the rule.
- **Fix the data, not the rule.** The tunnel made one IP out of every visitor; logging the real IP fixed both the false
  positive and the blind spot.
- **Trust headers only from your own proxy** (`RemoteIPInternalProxy`), or anyone can fake the IP in your logs.
- **A phone alert must mean "act now".** Route by whether there's an action, not by how scary the word "critical" is.
- **Build timelines by day**, and watch time zones: servers log UTC, Wazuh shows CST.
- **`sudo` and globs:** your shell expands `*` before `sudo` runs.
- **Telegram 404 = broken URL (often an empty variable), 401 = wrong token.** Bash never complains about an empty variable.
- Back up, `-t` check, restart, `is-active`: every rule change.

## 10. Closing out (12-15 → 12-16)

### The vulnerability inventory: 133k → 51k by removing old kernels
The Vulnerability Detection dashboard isn't alerts; it's the current list of every CVE matched to every installed package,
so my rules don't touch it. It showed about 86,000 findings, and **hermes was 99.97% of them** (pbs 15, command 6,
windows 3, t640-mon 2). Each top CVE counted **28**: one kernel hole, counted once per kernel sub-package (`kernel`, `-core`,
`-modules`, `-modules-core`, `-modules-extra`, …) and again for every kernel still installed.

Hermes removed its old kernels (`dnf remove --oldinstallonly`, keeping the running one):
| | Before | Mid-update | After |
|---|---|---|---|
| hermes | 86,818 | 122,228 | **51,408** |
| Critical | 132 | 187 | **77** |
| High | 8,709 | 12,286 | **5,156** |
| Medium | 72,174 | 101,699 | **42,679** |
| Low | 5,537 | 7,702 | **3,372** |
The jump in the middle was Wazuh listing the new package set before dropping the old one. What's left is mostly kernel CVEs
on the running kernel with no Red Hat fix yet; they shrink as kernel updates ship. View without the duplicates:
`NOT package.name: kernel*` in that page's search bar.

### The first real phone alert: Windows agent queue flooded (rule 204, level 12)
📱 `Wazuh L12 on windows / Agent event queue is flooded / rule 204 | 2026-12-16T07:35:22`, a minute after I turned the
laptop on. The same alert as Dec 4 14:05 (§5). At boot, Windows writes hundreds of events (services, logons, drivers) while
the agent runs its startup scans (inventory, configuration assessment, registry integrity). For a few seconds that's more than
the default **500 events/s** into a **5,000-event** queue, and everything past it is **dropped**: Wazuh is blind on that
machine right when persistence (new services, startup entries) would show up. Fixed, not silenced.

Windows laptop, PowerShell as Administrator:
```
Copy-Item "C:\Program Files (x86)\ossec-agent\ossec.conf" "C:\Program Files (x86)\ossec-agent\ossec.conf.bak-2026-12-16"
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```
```
<client_buffer>
  <disabled>no</disabled>
  <queue_size>20000</queue_size>
  <events_per_second>1000</events_per_second>
</client_buffer>
```
```
Restart-Service WazuhSvc
Get-Service WazuhSvc          # Running
```
Queue 5,000 → 20,000 (4× room for a burst); send rate 500 → 1,000/s (the maximum). **Proved:** restarted the laptop, no 204.

### The wazuh VM: patched, still on 24.04, Wazuh locked
```
sudo apt update
apt list --upgradable                                        # Ubuntu packages only, nothing wazuh-*
sudo apt-mark hold wazuh-manager wazuh-indexer wazuh-dashboard
sudo apt upgrade -y
sudo reboot
lsb_release -d                                               # Ubuntu 24.04.x LTS
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard   # active ×3
```
`apt upgrade` never changes the Ubuntu release; only `do-release-upgrade` does, and Wazuh 4.14 supports up to 24.04.
`apt-mark hold` keeps a routine update from moving Wazuh's own parts (the repo is also disabled on purpose).
All 7 agents reconnected on their own.

### pbs disk
`df -h /` on pbs: **6%** used, down from 100% on Dec 2. The machine behind the 154,000 alerts is healthy.

## 11. Status
**Wazuh tuning: complete.**
| Check | Result |
|---|---|
| Biggest noise sources measured and resolved | ✅ 1007 (kept, cause fixed) · 31151 (fixed at the source) · 23502 (silenced) |
| Level 10+ tier reviewed, every alert explained | ✅ |
| Custom rules, tested and documented | ✅ 100100, 100101, 100102 |
| Real visitor IPs behind the tunnel | ✅ |
| Level 10+ reaches my phone | ✅ tested with sudo, then a real 204 |
| Agent drops events at boot | ✅ fixed, verified on restart |
| Manager patched, release pinned | ✅ |

**Left on purpose (decisions, not open work):**
- **Wazuh version upgrade** (the "New release" banner): staying on 4.14 with the repo disabled and packages held; an upgrade
  will be its own planned session.
- **Level 3–7 polish** (a "tell me once" frequency rule, Windows registry and dpkg noise): never reaches the phone.
- **ImageMagick on t640-mon:** belongs to hardening that box, not to Wazuh.
- **Detections for real attacks** (lab attacks mapped to MITRE ATT&CK): the next phase, which uses Wazuh rather than finishing it.

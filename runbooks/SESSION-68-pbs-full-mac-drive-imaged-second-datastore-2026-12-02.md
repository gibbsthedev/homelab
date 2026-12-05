# SESSION 68: PBS hit 100%, a salvaged Mac drive imaged and turned into a second datastore
**Date:** 2026-12-02 (morning, about 07:15 → 11:20 CST)
**Machines touched:** command, pbs, pve-node1
**Identifiers:** passwords, keys, serials, the certificate fingerprint and the FileVault hash are never written here (`xxxx`).

**Continuity:** follows `SESSION-67`. SESSION-66 tightened PBS retention because the 128 GB disk was cramped; that only
slowed the problem down.

---

## 1. Why: the backup server filled up
The PBS datastore `homelab` shares the 128 GB system disk with PBS itself. On 12-02 the 00:30 backup job **failed**,
and PBS showed:

| | Value |
|---|---|
| Datastore `homelab` | 97.51 GB used of 97.51 GB, **0 B available, 100%** |
| `df -h /` on pbs | `/dev/mapper/pbs-root  96G  91G  0  100%` |

The original plan (clone the 128 GB to a 500 GB NVMe) needed an NVMe USB enclosure I didn't have, so the plan changed:
a **salvaged 500 GB 2.5" HDD** from an old MacBook Pro becomes a **second datastore** over USB, and the 500 GB NVMe goes to
pve-node1 instead (a later session).

The drive had one complication: it's my wife's, **FileVault 2 encrypted**, and she wanted her data kept if possible.
So the order was: try to unlock it → keep a full copy → only then reuse it.

## 2. Try her password candidates (on command)
Plugged in with a USB-SATA adapter (UASP). `lsblk` / `lsusb -t`:
```
sdb  465.8G  APPLE HDD HTS545050A7E362  usb     → sdb1 200M · sdb2 465G · sdb3 619.9M
Bus 002 … Class=Mass Storage, Driver=uas, 5000M   (full USB 3 speed)
```
The FileVault hash had been extracted on 11-28/29 (built `fvde2john` from source; the packaged tools couldn't do it).
This time: a short list of candidates she gave me, plus rules and up-to-4-digit suffixes, with hashcat mode 16700 at
**`-w 1`** (the gentle workload: `-w 3` nearly overheated this laptop last time). Result: **Exhausted**, no match. command
stayed at ~54 °C. With her consent this was her own drive; nothing about the candidates or the hash goes in this repo.

## 3. Keep a full copy before wiping anything (on command)
The 1 TB HDD that came out of command's boot role in SESSION-67 has ~840 GB free:
```bash
sudo mount /dev/sda2 /mnt/olddisk
tmux new -s macimage
sudo dd if=/dev/sdb of=/mnt/olddisk/mac-hdd-2026-12.img bs=4M status=progress conv=noerror,sync
```
- Inside **tmux**, so closing the terminal couldn't kill a 1.5-hour job.
- Checked `if=` (the Mac drive) and `of=` (a file) twice: reversed, that command overwrites the source.
- **Result:** 500,112,031,744 bytes in 6,089 s (**82 MB/s** average, 109 MB/s at the start), **no read errors**.

`fdisk -l` on the image showed the same three partitions (200M EFI · 465G Apple Core Storage · 619.9M Apple boot), plus:
```
GPT PMBR size mismatch (976773167 != 976781311) …
The backup GPT table is not on the end of the device.
```
`conv=sync` had padded the last partial 4 MB block with zeros, so the file was a few MB longer than the disk. The fix is to
trim it to the disk's exact size (976,773,168 sectors × 512 bytes), not to let a tool "repair" the table:
```bash
sudo truncate -s 500107862016 /mnt/olddisk/mac-hdd-2026-12.img
sudo chmod 600 /mnt/olddisk/mac-hdd-2026-12.img
udisksctl power-off -b /dev/sdb
```
Her data is now kept as a byte-for-byte image; the hash stays on command for any future guesses.

## 4. The new datastore (on pbs)
`lsblk` on pbs: `sda` 119.2G (PBS's own SSD, never touched) and `sdb` 465.8G APPLE HDD over usb. `smartctl -H` →
**PASSED** (over USB it falls back to an attribute check; the full extended test had passed on 11-28).

**The OS disk was full too.** Before creating anything, PBS needed room to write its config:
```bash
apt clean                         # freed ~55 MB
journalctl --vacuum-size=50M      # freed nothing (journal already small)
```
55 MB is enough: a new datastore's config is a few small files; its data lands on the new disk.

PBS GUI:
| Step | Setting |
|---|---|
| Storage / Disks | Wipe `sdb` |
| Directory → Create | `sdb`, **ext4**, name **`homelab-hdd`**, ☑ Add as Datastore, ☐ **Removable** (always attached; removable is for rotated drives) |
| Prune job | **04:00**, keep last 3 · daily 7 · weekly 4 · monthly 3 (465 GB has room for normal retention again) |
| Garbage collection | **04:30** (after the 00:30 backup and the prune) |
| Verify job | **Sun 05:00**, skip verified, re-verify after 30 days |
| Permissions | **DatastoreBackup** on `/datastore/homelab-hdd` for the token **and** the user (see §5) |

## 5. Adding it on pve-node1: three failures, three lessons
Goal: reuse the existing token secret and fingerprint without typing or displaying either.
```bash
FP=$(awk '/pbs: pbs-homelab/{f=1} f && /fingerprint/{print $2; exit}' /etc/pve/storage.cfg)
PW=$(cat /etc/pve/priv/storage/pbs-homelab.pw)
```

| Attempt | Error | Cause |
|---|---|---|
| 1 | `uninitialized value $password` + **401 Unauthorized** | No `--password`, **and** a typo: `pve-backups@pbs` |
| 2 | same | `pvesm add` doesn't read a pre-copied `.pw` file; it tests the login with what's on the command line |
| 3 | **Cannot find datastore 'homelab-hdd', check permissions** | Login worked; the **token** had DatastoreBackup on the new datastore, the **user** didn't |

**PBS rule:** an API token's effective permissions are the **intersection** of the token's ACL and its owning user's ACL.
A token can never do more than its user. Adding **User Permission** `pve-backup@pbs` → DatastoreBackup on
`/datastore/homelab-hdd` fixed it (the old datastore had both entries, which is why it worked).

```bash
pvesm add pbs pbs-hdd --server 192.168.10.30 --datastore homelab-hdd \
  --username 'pve-backup@pbs!pve-node1' --fingerprint "$FP" --password "$PW" \
  --content backup --prune-backups keep-all=1
unset PW
pvesm status | grep pbs
```
```
pbs-hdd       pbs  active  479596204    265252  454895292   0.06%
pbs-homelab   pbs  active  100334656  95136204      55516  94.82%
```
`keep-all=1`, as before: pve-node1 never deletes; PBS's prune job does.

## 6. Proved
Datacenter → Backup → 00:30 job → storage **`pbs-hdd`** → Run now.
- **10:20:22 → 11:16:32** (56 min, the first full copy onto an empty HDD), no error.
- PBS → `homelab-hdd` → Content: **vm/101 (hermes)** and **vm/102**, one snapshot each.

## 7. State at end of session
| | |
|---|---|
| pbs datastores | `homelab-hdd` (465 GB USB HDD, **receives nightly backups**) · `homelab` (128 GB OS disk, full, kept read-only as history) |
| pbs root filesystem | still ~100%: the old datastore lives there. Nothing new writes to it |
| command | 1 TB HDD holds the Mac drive image (600, root-only) |

## 8. Lessons learned
- **A datastore on the OS disk fills the OS too.** 100% datastore = 100% root. Separate disks for data.
- **Image before you wipe** anything that might hold someone's data. `dd` inside **tmux**, check `if=`/`of=` twice.
- **`conv=sync` pads the last block.** A GPT "size mismatch" on an image can be padding: trim to the exact size.
- **`smartctl` over USB** may say "SMART Status not supported" and fall back to attributes: the adapter, not the drive.
- **PBS tokens = token ACL ∩ user ACL.** Give the user and the token the role on a new datastore.
- **`pvesm add pbs` needs `--password`** to test the login; pull secrets into variables, never onto the screen.
- **Removable datastore = rotated drives.** An always-attached USB disk is a normal datastore.

## 9. Next
1. Confirm tonight's 00:30 incremental lands on `pbs-hdd` (minutes, not an hour).
2. 500 GB NVMe into pve-node1 (riser + adapter) → `ssd500` storage → **restore tests** (file-level, then full VM, network disconnected).
3. After a passing restore + a week of good nights: remove the old `homelab` datastore and give PBS its root disk back.
4. Move the HDD into a 2.5" USB enclosure.

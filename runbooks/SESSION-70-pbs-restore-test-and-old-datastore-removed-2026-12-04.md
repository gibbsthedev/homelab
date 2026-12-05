# SESSION 70: Restore test from PBS passed, old full datastore deleted
**Date:** 2026-12-04 (afternoon, about 14:40 → 15:55 CST)
**Machines touched:** pve-node1, pbs
**Identifiers:** secrets, serials and fingerprints stay out of this repo (`xxxx`).

**Continuity:** follows `SESSION-69`. SESSION-68 moved backups to `homelab-hdd` and left the old full `homelab` datastore
alone "until a restore test proves the new one". This is that test, and the cleanup it unblocked.

---

## 1. Restore both VMs onto `ssd500` as throwaway copies
From pve-node1 → storage `pbs-hdd` → Backups → **Restore**, with **Storage `ssd500`**, **Unique ☑** (new MACs),
**Start after restore ☐**.

| Copy | Source | Disks | Result |
|---|---|---|---|
| **901** | wazuh (VM 102) | 60G on `ssd500` | 64,424,509,440 bytes in 298 s, **206 MB/s**, TASK OK |
| **902** | hermes (VM 101), snapshot `vm/101/2026-12-04T06:30:03Z` (last night's 00:30 job) | 72G + 20G on `ssd500` | TASK OK |

This also confirmed that the nightly job writes to `homelab-hdd` (`pve-backup@pbs!pve-node1@192.168.10.30:homelab-hdd`).

## 2. Cut the network before booting
The copies have the same in-guest static IPs as the real VMs. Booting one with a live NIC would knock the real Hermes or
Wazuh off the network. Hardware → Network Device → **Disconnect** on both, then checked:
```
qm config 901 | grep net0   → …,bridge=vmbr0,firewall=1,link_down=1
qm config 902 | grep net0   → …,bridge=vmbr0,firewall=1,link_down=1
```
Both disks sat on `ssd500`, and both copies had new MACs.

## 3. Boot the Hermes copy, then delete both
```
qm start 902
```
Console: it booted to the login prompt, logged in as ec2-user, and the home directory and files were all there.
**Backup proven.** Then:
```
qm stop 902
qm destroy 901 --purge     # vm-901-disk-0 removed
qm destroy 902 --purge     # vm-902-disk-0, vm-902-disk-1 removed
```
`onboot: 1` came along in the restored configs. It didn't matter because the copies were destroyed right away, but a
restored VM that's kept needs `--onboot 0`.

## 4. Delete the old `homelab` datastore
State of `homelab-hdd` before: **38.92 GB of 466.08 GB (8.35%)**, 2 VM groups, 6 snapshots, dedup **12.69**.
Verify All was skipped: the restore had just read and checked every chunk of the newest snapshots, and the Sunday
verify job covers the rest.

1. pve-node1: `pvesm remove pbs-homelab` (removes only the storage entry, no data).
2. PBS → `homelab` → Prune & GC Jobs / Verify Jobs: no prune or verify jobs left. The daily GC belongs to the
   datastore and went with it.
3. PBS shell:
   ```
   proxmox-backup-manager datastore list                       # homelab + homelab-hdd
   proxmox-backup-manager datastore remove homelab --destroy-data true
   df -h /
   ```
**Root filesystem: 100% (SESSION-68) → 5%.** The 128 GB SSD is now OS only.

## 5. Lessons
- A backup isn't proven until it boots. Restore to a new VMID, on other storage, with the NIC disconnected.
- **Unique ☑** on restore gives new MACs; static in-guest IPs still clash, so `link_down=1` is what keeps it safe.
- Restores copy the config, `onboot` included.
- Keep the old datastore until the restore passes, then delete it in order: storage entry on the client → its jobs →
  the datastore itself.

## 6. Next
- [ ] Attacker VM on `ssd500`, VLAN 20 behind OPNsense (Garuda + BlackArch repo)
- [ ] Restore FROM R2 (offsite download) — still untested
- [ ] Enclosure for the bare USB HDD on pbs

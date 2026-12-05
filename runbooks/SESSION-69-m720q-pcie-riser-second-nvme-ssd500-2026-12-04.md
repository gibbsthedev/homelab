# SESSION 69: A second NVMe in pve-node1 through the M720q's PCIe riser → `ssd500`
**Date:** 2026-12-03 evening (first attempt, stopped) → 2026-12-04 about 02:55 → 03:25 CST (done)
**Machines touched:** pve-node1 (Lenovo M720q)
**Identifiers:** serials and MACs stay out of this repo (`xxxx`).

**Continuity:** follows `SESSION-68`. The 500 GB NVMe originally meant to replace PBS's disk went to pve-node1
instead. It gives fast VM storage for the planned attacker VM (Garuda + BlackArch tools, VLAN 20) and for restore tests.

---

## 1. Parts
| Part | What it is |
|---|---|
| PCIe riser, Lenovo Tiny5 style (board marked `BA7H70 REV 1.2`, sold as 01AJ940) | Plugs into the M720q's internal `PCIE 8X` slot and turns it sideways. It came with a black rear bracket. |
| GLOTRENDS PA09-HS | PCIe x4 → M.2 NVMe adapter card, with heatsink, thermal pad and rubber bands |
| SanDisk Optimus GX 7100 500 GB | M.2 2280 NVMe SSD |

The M720q has no second M.2 slot on top. PSREF lists the PCIe card and the 2.5" drive as **mutually exclusive**, so the
empty 2.5" tray comes out for good.

## 2. Building the card
1. Heatsink and rubber bands go on the **SSD first**: blue pad on the label side, heatsink on top, bands around the SSD
   and heatsink only. You can't get the bands on once the SSD is screwed to the card.
2. SSD into the M.2 slot at an angle, pressed flat, screwed at the **2280** hole.
3. The black bracket from the riser kit is made for 4-port NICs. On this card only **one** of its tabs lines up with
   the card's two bracket holes. Buyer reviews of the same riser say the same thing about non-NIC cards. In the end the
   card went in with **no bracket**: it's light, and the riser holds it.

## 3. First attempt (12-03): wrong order, stopped
I put the riser into the motherboard first and tried to slide the card into it afterwards. Nothing lined up:
- The card sits up at the riser's slot height, over the rear I/O. The space it needs is taken by the **optional
  DisplayPort module** (the small board with the "DP" rear plate).
- An x4 card in an x16 slot goes in at the **back** (keyed) end of the slot. With the riser already fixed in place,
  there's no way to get the card there.

Stopped for the night and looked up how other people do this install. All of them build it the same way:
card into the riser **first**, then the riser + card go in as **one unit**, and the DisplayPort module comes out.

## 4. The install that worked (12-04)
pve-node1 was powered off cleanly first (`qm shutdown` each VM, `pgrep -a vzdump` empty, `shutdown -h now`). The
00:30 PBS backup had already finished. Prune/verify/GC run on the PBS box, so they weren't affected.

1. Lid off, 2.5" tray out.
2. **DisplayPort module out:** black screw on its board, then lift it straight up off its connector. Bagged and kept,
   so the change can be undone. The other video port (DP2/HDMI2) is still there, and the host runs without a monitor anyway.
3. **Card into the riser outside the case.** The x4 fingers use the keyed end of the x16 slot; the rest stays empty.
4. **Riser + card in as one unit**, straight down into `PCIE 8X`. The card lies flat over where the DP module was, SSD
   side up, back edge against the back wall. The keyhole rear plate stays on, because the card has no ports.
5. Riser screwed to the side of the case. Lid on and checked that it doesn't press on the heatsink.

## 5. Proof
```
root@pve-node1:~# lsblk -d -o NAME,SIZE,MODEL
NAME      SIZE MODEL
nvme1n1 238.5G SAMSUNG MZVLB256HAHQ-000L7
nvme0n1 465.8G Sandisk Optimus GX 7100 500GB
```
- The new drive took the name `nvme0n1`, and the Samsung boot drive became `nvme1n1` (`/boot/efi` is now `nvme1n1p2`).
  Harmless: Proxmox mounts by UUID/LVM, and it booted normally. Only commands that use `nvme0`/`nvme1` by name need care.
- VMs 101 (hermes) and 102 (wazuh) came back through bulk start at 03:08.

## 6. The new storage: `ssd500` (web UI)
1. pve-node1 → **Disks** → the row that says **SanDisk Optimus GX 7100** → **Wipe Disk** (03:22). Picked by model name,
   not by device name, because the names had just swapped.
2. **Disks → LVM-Thin → Create: Thinpool** on that disk, name `ssd500`, **Add Storage** ☑ (03:22:58).
3. `ssd500 (pve-node1)` shows in the tree next to `local`, `local-lvm`, `pbs-hdd`, `pbs-homelab`.

Existing VMs don't move by themselves. ssd500 is used by new VMs (pick it as the disk location), by an extra disk added
to a VM (Hardware → Add → Hard Disk), or by moving a VM's disk to it (Disk Action → Move Storage, works while running).

## 7. Lessons
- **Look up the procedure before touching the hardware.** Three people had documented this exact install. Reading one
  first would have saved an evening.
- **Riser installs: card into the riser first, then the whole assembly into the board.**
- An x4 card in an x16 slot is normal: line up the card's gap with the slot's divider at the keyed end.
- The bracket that comes with a riser kit is usually made for the common use (4-port NICs). Check it against your card.
- Adding an NVMe can rename the existing one. Choose disks by **model** in the UI, and never wipe by `nvmeX` from memory.

## 8. Next
- [ ] Restore test onto `ssd500`: file-level, then a full VM to a new VMID with its NIC disconnected.
- [ ] Attacker VM on `ssd500`, on VLAN 20 behind OPNsense (Garuda + BlackArch repo).
- [ ] Decide whether Wazuh's disk moves to `ssd500` (its logs grow fastest).
- [ ] Delete the old full `homelab` datastore on PBS after the restore test (steps in SESSION-68).

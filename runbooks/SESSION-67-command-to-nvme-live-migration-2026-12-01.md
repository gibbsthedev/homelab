# SESSION 67: command moved from a hard drive to an NVMe SSD, live, with nothing to reconfigure
**Dates:** 2026-11-29 → 2026-12-01
**Machines touched:** command (HP 17-by0xxx admin laptop)
**Identifiers:** passwords, keys, MACs, serials and disk UUIDs are never written here (UUIDs shown as `xxxx`).

**Continuity:** follows `SESSION-66`. Corrects a hardware note from SESSION-66 about command's storage.

---

## 1. Why
command is my admin laptop: SSH shortcuts and keys for every device, a Wazuh agent, all my tools. It ran Linux Mint 22.3 on a
**1 TB 5400 rpm hard drive**, which made anything touching lots of small files slow. I had a spare **256 GB NVMe SSD**.

## 2. A correction: command has an M.2 slot after all
SESSION-66 said command had "no M.2 socket: an NVMe needs HP's SSD daughterboard, cable and bracket." I bought the
daughterboard (HP L24487-001, listed for the 14-CF, about $13). When it arrived it looked SATA-only: a thin ribbon of about
12 wires (enough for SATA, not for NVMe) and a small 5 V → 3.3 V regulator on the board.

So I took a clear photo of the motherboard instead, and it told the real story:

| On the board | What it means |
|---|---|
| Connector **CN1900**, labelled **`SSD`**, two rows of fine pins with a key notch | A native M.2 socket, not a ribbon connector |
| **`P3V3S_SSD`** next to it | A 3.3 V supply made for that socket |
| A brass standoff about **80 mm** away | Where an M.2 **2280** drive screws down |

What I'd called a ribbon connector in November was this socket. The daughterboard is now a spare part.

**Fit test** (battery disconnected first): the 256 GB NVMe went straight into CN1900 and showed up as `nvme0n1` (238.5G).
It still had old partitions from a previous Windows install (2G / 16M / 236.5G; the 16M is Windows' reserved partition).
Nothing on it was worth keeping, so I wiped it.

## 3. The migration
Starting point: `sda1` 512M vfat `/boot/efi`, `sda2` 931G ext4 `/` (30 GB used), a 2 GB `/swapfile`. UEFI boot.

I copied the running system instead of reinstalling, so SSH keys, the Wazuh agent and every setting came across unchanged.

**Wipe and partition the NVMe** (every destructive command names `nvme0n1`; `sda` is never touched):
```
sudo apt install -y smartmontools gdisk
sudo smartctl -H -A /dev/nvme0n1
sudo sgdisk --zap-all /dev/nvme0n1
sudo sgdisk -n1:0:+512M -t1:ef00 -c1:EFI -n2:0:0 -t2:8300 -c2:mint-root /dev/nvme0n1
sudo mkfs.vfat -F32 -n EFI /dev/nvme0n1p1
sudo mkfs.ext4 -L mint-root /dev/nvme0n1p2
```

**Copy the live system:**
```
sudo mount /dev/nvme0n1p2 /mnt/newroot
sudo mkdir -p /mnt/newroot/boot/efi && sudo mount /dev/nvme0n1p1 /mnt/newroot/boot/efi
sudo rsync -aAXHx --info=progress2 --exclude=/swapfile / /mnt/newroot/
sudo rsync -aAX /boot/efi/ /mnt/newroot/boot/efi/
```
`-x` stays on one filesystem, so `/proc`, `/sys` and the target itself are skipped; the boot partition gets its own copy.
About **27.5 GB in ~20 minutes at ~22 MB/s**. The hard drive was the bottleneck: ~700,000 small files. rsync's percentage
was useless while it was still discovering files; `df -h` on both sides showed real progress.

**Point the copy at its new disk.** The copied `/etc/fstab` still named the hard drive. I pulled the UUIDs from the system
instead of typing them:
```
OLDROOT=$(findmnt -no UUID /)
OLDEFI=$(findmnt -no UUID /boot/efi)
NEWROOT=$(sudo blkid -s UUID -o value /dev/nvme0n1p2)
NEWEFI=$(sudo blkid -s UUID -o value /dev/nvme0n1p1)
sudo sed -i "s/$OLDROOT/$NEWROOT/; s/$OLDEFI/$NEWEFI/" /mnt/newroot/etc/fstab
cat /mnt/newroot/etc/fstab                 # / = xxxx (NVMe), /boot/efi = xxxx (NVMe)
sudo fallocate -l 2G /mnt/newroot/swapfile && sudo chmod 600 /mnt/newroot/swapfile && sudo mkswap /mnt/newroot/swapfile
```

**Install the bootloader on the NVMe from inside the copy:**
```
for d in dev proc sys run; do sudo mount --rbind /$d /mnt/newroot/$d; done
sudo chroot /mnt/newroot grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
sudo chroot /mnt/newroot update-grub
cat /mnt/newroot/boot/efi/EFI/ubuntu/grub.cfg   # search.fs_uuid points at the NVMe root
```
I kept the standard `ubuntu` ID: a custom one can leave Secure Boot's signed GRUB at a bare prompt. `update-grub` also found
the old install ("Linux Mint 22.3 on /dev/sda2") and added it to the menu, which made the fallback one menu choice away.
`umount -R` said "target is busy" (the desktop session holds part of the bind-mounted `/run`); a `sync` and reboot handled it.

## 4. HP's firmware kept booting the old drive
The first reboot came up on `/dev/sda2`. `efibootmgr -v` showed why:

| Entry | Boots from | Position |
|---|---|---|
| Boot0000 `ubuntu` | hard drive's boot partition | 1st |
| Boot3000 | HP "Internal Hard Disk or SSD" | 2nd |
| Boot0001 `ubuntu` | NVMe's boot partition | 3rd |

`sudo efibootmgr -o 0001,0000,3000,2001,2002` (it rejected `2004`, an entry in the order list that doesn't exist) set the
right order, but **the firmware put the hard drive back first on every reboot, six times**. Some HP laptops do this.

**Fix:** set the order in the BIOS itself (F10 → boot options → UEFI boot order, NVMe above the hard drive). The next boot
showed the NVMe's GRUB menu (the one listing the old install "on /dev/sda2"). Top entry →
```
findmnt /          # /dev/nvme0n1p2
swapon --show      # /swapfile 2G
```
**Done.** command now runs from the NVMe and is noticeably snappier.

If HP ever reverts the order, the backstop is to edit the hard drive's small GRUB stub (`EFI/ubuntu/grub.cfg` on its boot
partition) so its `search.fs_uuid` names the NVMe root. Then whichever disk the firmware starts, the NVMe system loads.

## 5. State at end of session
| | |
|---|---|
| command boot disk | **256 GB NVMe** in the native M.2 slot (CN1900) |
| Old 1 TB hard drive | Untouched, bootable from the GRUB menu as a fallback |
| HP daughterboard (L24487-001) | Spare, not needed |

## 6. Lessons learned
- **Photograph the board before buying parts.** One clear photo showed a native M.2 socket; I'd already paid for an adapter.
- **Silkscreen tells the truth:** `SSD`, a dedicated 3.3 V rail and a standoff 80 mm away mean an M.2 2280 slot.
- **Ribbon width tells you the bus:** about 12 conductors can carry SATA, not PCIe NVMe.
- **`rsync -aAXHx` plus a separate copy of the boot partition** migrates a live Linux install; take UUIDs from `findmnt`/`blkid`, never type them.
- **Watch `df`, not rsync's percentage**, while rsync is still discovering files.
- **Firmware can override `efibootmgr`.** If the order reverts, set it in the BIOS, or point the old disk's GRUB stub at the new root.
- **Keep the old disk untouched** until the new one has run for a while.

## 7. Next
1. Reboot without touching anything and confirm it still lands on the NVMe; `update-grub` once from the NVMe (the menu label says "Ubuntu" because it was built in a chroot).
2. After about a week, decide the 1 TB hard drive's future (data drive or wipe).
3. PBS: the `homelab` datastore reached **96%** on 12-01. Adding capacity is the next job.

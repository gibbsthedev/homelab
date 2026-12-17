# vuln-lab

A sealed lab for running **real, recently published vulnerabilities** (2026 CVEs, from [Vulhub](https://github.com/vulhub/vulhub)):
spin up the vulnerable app, exploit it, watch what the attack looks like, patch it and prove the exploit fails, then destroy it.

This folder has its own numbering, starting at `SESSION-01`. The main build log is in [`../runbooks/`](../runbooks/).

## The safety design

```
pve-node1 (Proxmox)
 ├─ vmbr0  ── real network (VLAN 10 · servers) ── OPNsense ── internet
 │            ▲
 │            └─ vuln-lab's NIC is plugged in here ONLY to download images. Nothing vulnerable runs while it is.
 │
 └─ vmbr99 ── NO physical port, NO IP: a room with no door
              └─ VM 199 "vuln-lab"  (Debian 13 + Docker)
                   ├─ target containers   (the vulnerable app for that session)
                   └─ attacker container  (kali-lab, my own Kali image)
```

| Rule | Why |
|---|---|
| Vulnerable containers only run while the NIC is on `vmbr99` | If an exploit escapes its container, it lands in a VM with nowhere to go |
| The attacker runs inside the same VM | Nothing outside the VM is ever pointed at |
| No ports exposed from the lab | Nothing on my real network can reach a vulnerable service |
| The VM is left out of backups | It's disposable, so it never gets restored by accident |
| The `clean` snapshot was taken with the NIC on `vmbr99` | A Proxmox snapshot also saves the VM's hardware settings, so **rolling back always comes back sealed** |
| Access while sealed = Proxmox Console only | The console comes from the hypervisor, not the network |

## How each CVE session works

1. Roll back to `clean` (sealed).
2. NIC → `vmbr0`, `docker compose pull` (download only), NIC → `vmbr99`, prove there's no way out.
3. `docker compose up -d`, exploit from the `kali-lab` container.
4. Watch it: app logs, `tcpdump` on the Docker network, and what a defender would alert on.
5. Patch to the fixed version, re-run the exploit, show it fails.
6. `docker compose down -v`, roll back to `clean`, write it up.

## Sessions

| # | Session | What |
|---|---|---|
| 01 | [`SESSION-01`](SESSION-01-sealed-lab-build-2026-12-16.md) | Built the lab: sealed bridge, VM, Docker, Vulhub, attacker image, isolation proven, `clean` snapshot |
| 02 | [`SESSION-02`](SESSION-02-cve-2026-24061-telnetd-root-without-password-2026-12-16.md) | **CVE-2026-24061** GNU telnetd: `USER="-f root"` → root with no password. Exploited, decoded on the wire, detection rule written, fixed in 2.8 and re-tested |
| 03 | [`SESSION-03`](SESSION-03-cve-2026-27944-nginx-ui-backup-key-leak-to-admin-2026-12-16.md) | **CVE-2026-27944** Nginx UI: unauthenticated backup + its AES key in the reply → decrypted by hand → node secret → admin + rogue user. Kali v2 + new `clean`. Fixed in 2.3.3 and re-tested |

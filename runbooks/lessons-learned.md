## 2026-07-15 - Flash Drive Patience
- Remember to wait until the flash drive finishes writing before pulling and use umount command to safely remove. 

## 2026-07-15 - Apartment network needs investigation
- M720q plugged into apartment ethernet wall jack. 
- Internet is SHARED WiFi
- Linux Mint Laptop Wifi: 100.110.148.128/26, gw 100.110.148.129

## 2026-07-16 - Foundation Complete
- GL.iNet Beryl AX connected to apt WiFi as uplink
- M720q reached at static IP: 192.168.8.2:8006
- Fixed subscription popup 
- Spent a lot of time fixing errors for apt upgrade, learned about 'cat <<' and 'EOF' multi-line is hard when you cannot copy paste
- Installed git on server

## 2026-07-17 -- Docker host built + agent migration started
- Created VM 'docker-agents' (VMID 100), Debian 13.6, on pve-node1. 
- Installed Docker CE successfully (hello-world verified).
- GOTCHA: Docker apt repo must be added BEFORE 'apt update', or packages show "no installation candidate." The long echo|tree command can fail on partial paste -- verify with 'cat docker.list'.
- Minimal Debian lacks common tools (sudo, rsync, curl) -- install as needed.
- User perms: 'usermod -aG docker rich' lets rich run docker w/o root. (but it takes effect on the next login). Enabling services needs root/sudo, not plain user. 
- Migration approach: AWS is cloud (public), home VM is behind NAT on apartment WiFi. AWS can't reach IN, but VM can reach OUT -- so I PULL data from the VM via rsync, not push from AWS.
- Transferred ~/.openclaw (6.3GB) from AWS (54.197.26.209) to VM via rsync over SSH, using the AWS .pem key (copied to VM, chmod 600).

## 2026-09-06 -- SG300 Layer 3 migration; the Beryl trunk is impossible
- Beryl AX (GL-MT3000) CANNOT do 802.1Q bridge VLAN filtering. LuCI draws the
  table, kernel can't deliver it: kernel 5.4.211, OpenWrt 21.02, target
  mediatek/mt7981, and `bridge` isn't even installed. Save & Apply rolls back
  after 90s every time. Don't retry this without a firmware upgrade first.
- LESSON: a UI offering a control is not proof the platform supports it.
  Get evidence (`ubus call system board`) before blaming your own config.
- LuCI rollback is a safety net, not a failure. Click **Revert changes** to
  discard staged config -- **Dismiss** only hides the banner and leaves it staged.
- GOTCHA: spent a whole diagnosis believing I was on the wired fallback while
  `enp1s0` was DOWN with no IP -- the session was on WiFi the entire time.
  ALWAYS prove the path with `ip route get <target>`, never assume.
- An unconfigured SG300 port reports `Port Mode: Trunk` by default. That's not
  a trunk -- read the VLAN membership table, not the one-word mode label.
- `set system mode router` is typed at the `#` prompt, NOT in `configure terminal`.
- A mode change WIPES startup-config and reboots -- in BOTH directions. L3 -> L2
  later is a second rebuild, not an undo.
- After the wipe SSH was OFF (port 22 refused). Web GUI is still on by default:
  recovered via http://192.168.8.165 and re-enabled `ip ssh server`.
- In Router mode, `ip address` on a VLAN ADDS an interface (silently). In L2
  mode the same command MOVED management = lockout. Same command, opposite
  meaning, depending on mode.
- Static default route failed with `No such instance exists` -- not a syntax
  error. DHCP had already installed one (`D 0.0.0.0/0` in `show ip route`) and
  the slot was occupied. Check the route table before assuming bad syntax.
- Empty VLANs don't appear as connected routes until something is plugged in.
- Beryl needs static return routes or replies never come back:
  `192.168.10.0/24 via 192.168.8.165`, same for `.20.0/24`. Verify with
  `ip route | grep 192.168` on the Beryl -- a LuCI form entry is not proof.

## 2026-09-07 -- Routing proven; three failures that weren't routing
- SG300 firmware 1.1.2.0 (2011) has NO DHCP server. `ip dhcp ?` offers only
  information/relay/tftp-server. Earlier "syntax errors" were the feature not
  existing. Check `<command> ?` for existence before debugging syntax.
- Went with static addressing on VLAN 10/20. DHCP was never the goal -- routing
  and ACL policy are. Proxmox is static anyway.
- BIG GOTCHA: NetworkManager silently reverts `ip addr add`. Set the address,
  confirmed it in `ip route`, then every ping failed with "Network is
  unreachable" -- including the directly-connected gateway. The IPv4 address
  had vanished; only IPv6 link-local remained. Use `nmcli con mod` instead.
- TELL: "Network is unreachable" pinging a gateway on your OWN subnet means the
  route table isn't what you think. That ping needs nothing but ARP.
- Inter-VLAN routing VERIFIED end to end from VLAN 20. Read the TTLs:
  .20.1 ttl=64, .8.165 ttl=64, .8.1 ttl=63, 1.1.1.1 ttl=57. The drop to 63 at
  the Beryl IS the proof the switch routed -- one decrement per router hop.
- DNS failed while ping worked. dnsmasq on the Beryl logs it plainly:
  "Ignoring query from non-local network". Cause: `localservice='1'` means it
  only answers directly-attached subnets, and VLAN 20 reaches it by static
  route. Firewall was innocent (lan zone input=ACCEPT).
- Fixed NARROW (point the client at 1.1.1.1) instead of BLUNT
  (`localservice='0'`, which turns the router into an open resolver and leaves
  only the WAN firewall protecting it). Don't disable a security control
  globally to solve a local problem.
- TRAP avoided: adding a secondary br-lan IP inside 192.168.20.0/24 would make
  dnsmasq treat it as local -- but the resulting connected route would beat the
  static route via .8.165 and silently break the return path.
- Two default routes (wired metric 100, WiFi metric 600) is the same trap as
  every isolation test so far. WiFi off before testing, or the result lies.
- STILL OPEN: VLAN 20 can currently reach VLAN 10, .8.165, the Beryl, and all
  VLAN 1 hosts incl. pve-node1 and both VMs. VLANs are broadcast separation,
  NOT a security boundary. Isolation has to be written as ACL policy next.

## 2026-09 -- WhiteSky wall jacks dead; Juniper AP's spare port is a live uplink
- `cat /sys/class/net/<if>/carrier` is the fastest Layer 1 test -- 0/1, no
  interpretation needed. Answers "is there a signal at all" before DHCP, IP,
  or DNS can even be relevant. Check this before anything above it.
- Isolate hardware faults by holding everything constant except the one thing
  under test: same laptop, same cable, against three different far ends
  (three dead wall jacks, one known-good switch, one unknown AP port). The
  laptop/cable were cleared entirely because they returned carrier=1 against
  two of the three destinations.
- Three independent wall-jack drops failing at once, after previously
  working, points upstream (patch panel / managed switch) -- not three
  simultaneous independent cable failures.
- A building AP can carry a second, independent wired uplink port alongside
  its own WiFi/PoE feed. Worth checking on any managed-AP hardware before
  assuming wired access requires the property's dedicated jacks.
- 100.64.0.0/10 addresses are CGNAT space -- expected on shared/managed
  building internet, not a misconfiguration.
- Still open: whether that AP port allows multiple client MACs behind it.
  Test with ONE additional device before assuming it'll support the whole
  homelab switch.

## 2026-09-13 -- Juniper spare port is single-MAC locked; Beryl migration still viable
- Confirmed by direct test: the Juniper AP's spare Ethernet port serves DHCP
  to any MAC but only forwards traffic past ARP for the FIRST MAC it learned.
  A second device (Proxmox, after Mint had already used the port) got a
  lease and then hit "Destination Host Unreachable" pinging its own gateway
  -- reseating both cable ends changed nothing. Classic sticky-MAC / port
  security behavior on a managed building switch.
- This does NOT block using the port as Beryl's WAN: Beryl already presents
  ONE MAC to the outside via NAT, same as it does today over WiFi. The lock
  only matters for devices plugged in raw, not behind a NAT router.
- Real throughput case for doing it anyway, independent of the above:
  FBI (via Beryl WiFi-repeater WAN) = 52 Mbps down / 94 up.
  WhiteSky-Prose direct = 203 Mbps down / 324 up. ~4x/~3.4x gap, same
  latency -- confirms the bottleneck is Beryl's WiFi-repeater WAN hop
  specifically, not WhiteSky throttling the apartment.
- GOTCHA: interrupted `dhclient -r && dhclient` with Ctrl-C mid-request --
  it fell back to a stale cached lease instead of failing cleanly. Let DHCP
  commands finish or time out; don't interrupt mid-negotiation.
- GOTCHA: `curl --interface <if>` pins the socket to that NIC but grants NO
  route. If that interface has no default route of its own (traffic-shifted
  scenario, only the OLD interface/bridge still holds `default via ...`),
  every request fails even though the interface and its own IP are fine.
  Needed an explicit `ip route add <target> via <gw> dev <if>` per target.
  Same failure mode as every NetworkManager stale-route trap this session,
  just on Proxmox instead of Mint.
- `speedtest-cli` (python/Ookla classic tool) returned a nonsense multi-day
  ping and ~1Mbit reading -- broken tool, not a broken network. Prefer a
  direct `curl -o /dev/null -w ...` against a known file host when this
  tool gives an implausible number.
- `apt install` hanging at "0% Working" with no error, on a host whose only
  route to the internet is dead, looks like a package-manager problem and
  is actually the routing problem one layer down. Check `ip route` before
  troubleshooting apt itself.

## 2026-09-20 -- ACLs on the SG300; wall jacks were a dead outlet
- CONCEPT: an ACL is read top-to-bottom, FIRST MATCH WINS, then it STOPS.
  Specific denies must go ABOVE the general permit. `permit ip any any` on
  line 1 makes every rule below it dead code that looks like security.
- CONCEPT: every Cisco ACL has an INVISIBLE `deny all` at the bottom. An
  empty ACL applied to an interface blocks 100% of traffic. Build the rules
  first, attach the ACL last. Also why the final rule must be an explicit
  `permit ip any any` or internet traffic dies too.
- CONCEPT: these ACLs are STATELESS -- no memory that you sent a request, so
  return traffic is judged cold against the same rules. AWS Network ACLs are
  stateless the same way; AWS Security Groups are STATEFUL and auto-allow
  return traffic. Real interview question, real production footgun.
- BIG ONE: VLANs are broadcast separation, NOT a security boundary. Before
  the L3 migration VLAN 20 was isolated only because nothing routed between
  segments (isolation by ABSENCE). Building a router removed that. Isolation
  then has to be written as explicit policy or it does not exist.
- Wildcard masks are the INVERSE of subnet masks: 1=wildcard(ignore),
  0=hit(must match). Whole /24 = 0.0.0.255 (not 255.255.255.0). Single host
  = 0.0.0.0. The switch helpfully rewrites `x.x.x.x 0.0.0.0` as `host x.x.x.x`.
- Use `ip` not `tcp` in the rule -- `ip` covers ICMP/TCP/UDP/everything.
  A tcp-only rule blocks web but leaves ping working = half a policy.
- Use EXTENDED not standard ACLs: standard matches source only, extended
  matches source AND destination. Policy about where traffic is GOING needs
  extended.
- FIRMWARE DEAD-END #3 (after `write memory` and `ip dhcp pool`):
  `service-acl` does NOT exist on `interface vlan X` on this image. The full
  VLAN-interface command list is just bridge/do/dot1x/end/exit/help/ip/
  ipv6/name/no/sntp. It DOES exist on physical ports. Bound to gi3 instead
  (the VLAN 20 access port) -- same effect, since all VLAN 20 traffic enters
  there. Only `input` direction is offered.
- METHOD: when a command is "Unrecognized," do NOT guess a second syntax.
  Run bare `?` in that context and enumerate what actually exists. Check
  other contexts too (VLAN interface vs physical port had different
  capabilities). Same move that cracked `set system mode router` and DHCP.
- VERIFY BY FUNCTION, not by config. Five destinations, three outcomes:
  own gateway + internet PASS, VLAN 10 + switch mgmt + VLAN 1 FAIL. If all
  five had worked the ACL wasn't enforced; if all five failed it was too
  broad. The SPLIT is the proof.
- ACL denies are SILENT -- 100% packet loss, no error message. Different
  from "Destination Host Unreachable" (that's ARP failing, a lower layer).
  Silence is deliberate: an explicit rejection confirms the target exists.
- Best proof was accidental: same ping to .8.165 = 100% loss from VLAN 20,
  0% loss from VLAN 1. Scope proven by contrast.
- Switching the laptop back to DHCP while still plugged into gi3 fails with
  "IP configuration could not be reserved" -- correct, there IS no DHCP
  server on VLAN 20. Move the cable to a VLAN 1 port first.

### Wall jacks: it was a dead outlet
- Found the structured media cabinet the original investigation concluded
  didn't exist. Wavenet 8-port patch panel, ports 1-4 punched and patched
  to a small unmanaged switch below it.
- The switch had NO LIGHTS. Swapped outlets -> lights on -> all three
  previously-dead wall jacks immediately gave carrier 1, a real WhiteSky
  CGNAT lease (100.110.30.7/22), and internet at ttl=59 / ~6.5ms.
- One dead outlet took out every jack in the apartment at once, which is
  exactly why all three failed simultaneously after previously working.
- The original diagnosis correctly predicted "common upstream failure" but
  assumed something sophisticated (reconfigured managed switch, unpatched
  ports). When the logical layer has nothing left to explain, GO LOOK AT
  THE PHYSICAL ONE.
- 6.5ms wired vs 13-14ms on either WiFi path. WhiteSky support cancelled.

## 2026-09-20 (evening) -- Staging the VLAN 10 migration; four silent config defects
- THEME: a config line accepted without error is NOT a config line that takes
  effect. All four defects tonight were that shape, and none would have been
  visible after the cutover -- they'd have surfaced as "sites are down" while
  ping worked fine.
- Tailscale OWNS /etc/resolv.conf on both VMs (MagicDNS, marked DO NOT EDIT).
  All queries go to 100.100.100.100 and forward upstream -- and that upstream
  was 192.168.8.1 (the Beryl) on both boxes. The `dns-nameservers` and `dns=`
  lines in the OS configs are decoration.
- Only surfaces under `sudo tailscale dns status`. Unprivileged output says
  "Access denied: dns-osconfig dump access denied" -- a non-root check shows
  nothing wrong.
- TWO SEPARATE TAILNETS exist: rgibbs21.rg@gmail.com (tail523202.ts.net, holds
  hermes) and richgibbs-prog@github (taila006d9.ts.net, holds docker-agents).
  A DNS change in one admin console does NOT affect the other VM. Both needed
  changing separately.
- Setting a global nameserver in Tailscale is ADVISORY until you also turn ON
  "Override DNS servers". With override off the client keeps preferring the
  captured local value. Force a re-fetch with
  `sudo tailscale set --accept-dns=true`.
- The Beryl's dnsmasq localservice='1' bites again -- same finding as session
  25, different victim. Any routed VLAN host pointed at 192.168.8.1 for DNS
  gets "Ignoring query from non-local network".
- Proxmox resolves its OWN node name via /etc/hosts and pveproxy binds based
  on it. A stale entry after an IP change makes the node go grey or the UI
  hang -- symptoms that look nothing like a hosts-file problem. This edit is
  LIVE immediately, unlike /etc/network/interfaces.
- `post-up /sbin/ethtool -K nico tso off` -- letter o, not zero. Erroring at
  every boot for months, so TSO was never actually disabled (GSO/GRO were).
  Offload-disabling on Realtek NICs is the classic fix for corrupt transfers
  under load; it had been running at two-thirds strength.
- DO NOT tag VLAN 10 on the VM's NIC in Proxmox. gi2 is an ACCESS port -- the
  switch places untagged frames into VLAN 10 itself. Tagging in Proxmox would
  double-tag into an access port and nothing would work. (VM100's self-report
  recommended this; it was guessing at an architecture it can't see.)
- `nmcli` reports the IN-MEMORY profile loaded at boot, not what's on disk. A
  staged static config being invisible to nmcli is CORRECT, not a failure.
- NetworkManager refuses to load a .nmconnection file unless it is mode 600.
- `qm guest exec <vmid>` runs commands as root inside a guest via the QEMU
  guest agent -- no network, no password. This is the real recovery path when
  a guest boots with broken networking, better than Tailscale because it
  doesn't depend on the network at all.
- `qm terminal 100` fails when no serial0 device is defined on the VM.
- Cloudflare Tunnel is an OUTBOUND connection from the VM. Cloudflare never
  dials in, so the VM's LAN address is irrelevant to it. What matters for site
  uptime is only how long the VM has no route and no DNS.
- STILL UNTESTED going into cutover: VLAN 10 has only ever been tested by a
  host with a second path available (Mint with WiFi up and /32 routes).
  "The path works" and "the path works as the SOLE path" are different claims.

## 2026-09-20 — VLAN 10 cutover (SESSION-36)

- A clean ping ladder names the broken layer: own IP → gateway → other VLAN →
  upstream router → internet → `getent hosts`. Each step adds one dependency.
- ttl=63 instead of 64 on a ping across VLANs is the switch's routing hop.
  Handy proof that traffic is being routed, not switched.
- The M720q can fall through to PXE network boot on reboot. That's the
  firmware not picking the disk, not the OS network config. F12 boot menu
  recovers it; fix the boot order in BIOS.
- Neither VM had `onboot: 1`. Check `qm config <id> | grep onboot` before any
  host reboot so a stopped VM isn't mistaken for a failure.
- After re-addressing, a fresh SSH host-key prompt is normal (new address,
  same key). "REMOTE HOST IDENTIFICATION HAS CHANGED" is not.
- Keep the address map handy after a migration: the only "outage" tonight was
  SSHing to the wrong VM.

## 2026-09-23 -- Beryl wired WAN + failover proven (SESSION-39)
- RESULT: 52/94 Mbps (WiFi-repeater WAN) -> 332/318 Mbps (wired WAN). Same
  test path (FBI WiFi) before and after, so the WAN link is the only variable.
- GL.iNet firmware only lets the WAN-LABELED port be WAN. Port Management's
  WAN/LAN toggle exists only on that port; the LAN tab has no such option.
  The plan to use the freed eth1 as WAN was impossible. Found by screenshotting
  the real screen BEFORE clicking.
- ORDER MATTERS: move the switch uplink OFF the WAN port first, then flip the
  port to WAN, then plug the wall jack in. Flipping to WAN with the switch
  still attached puts the whole internal network on the internet side.
- Manage from WiFi, not a wired laptop behind the switch, when moving the
  switch uplink -- the wired laptop loses the admin panel mid-change.
- Multi-WAN defaulted to Failover with Ethernet priority 1, Repeater 2. No
  change needed. A priority list is a claim, though -- not proof.
- FAILOVER TESTED by pulling the WAN cable during `ping -O 1.1.1.1`:
  57 sent / 57 received, 0% loss, both directions. A pulled cable drops link
  instantly, so the router swaps routes before health checks even fail.
- `ping -O` prints "no answer yet for icmp_seq=N" per lost packet. Without it
  Linux silently skips sequence numbers.
- JITTER is the tell, not average latency: wired 7.24-7.43 ms (0.2 ms spread),
  repeater 7.87-15.0 ms (7 ms spread). That spread is what makes calls stutter.
- TTL stayed 58 on both paths. TTL counts ROUTERS, not links -- both paths
  cross the same routers, only the medium changed.
- Pulling MINT's cable (different test): ~6 s outage, then Mint failed over to
  its own WiFi (already connected, lower-priority metric 600 vs 100). Slower
  than the Beryl only because the dead route took longer to withdraw.
- "Destination Host Unreachable FROM YOUR OWN IP" = your device couldn't reach
  the next hop; the packet never left the machine. Third failure signature,
  alongside silent ACL drops and 0%-loss redundancy.
- `ip route get 1.1.1.1` answers "which path am I using right now":
  dev enp1s0 = wired, dev wlp2s0 = WiFi. Confirmed Mint failed BACK to wired.
- Take a FRESH router backup after a change like this. The pre-change archive
  holds the old port layout; restoring it would silently undo the migration.

## 2026-09-25 -- Reboot test passed, VLAN 10 ACL, NTP started
- REBOOT TEST: full saved config (Router mode, 3 SVIs, VLAN 20 ACL) survived
  a cold `reload` intact. First time this was actually proven, not assumed.
- Doing this safely depended on a DHCP RESERVATION added on the Beryl first,
  pinning the switch's MAC to 192.168.8.165. Every VLAN 10/20 return route on
  the Beryl targets that IP by address, not by name -- without the
  reservation, a reboot that got a different lease would have silently taken
  down Proxmox, both VMs, and the public sites, with no symptom pointing at
  DHCP as the cause.
- VLAN 10 ACL (vlan10-policy): deny lab, deny switch mgmt login, permit
  everything else -- including VLAN 1, ON PURPOSE. These ACLs are stateless,
  so Proxmox's REPLIES to Mint (VLAN 10 -> VLAN 1) can't be told apart from a
  new connection by a stateless filter. Denying that direction breaks
  management entirely. Documented as an accepted limitation: real
  segmentation puts management on its own VLAN, separate from general VLAN 1
  traffic -- a future project, not today's fix.
- Same verify-by-function pattern as VLAN 20: 2 allowed / 2 denied from the
  Proxmox console, plus DNS and the live sites both still working.
- NTP: this firmware speaks SNTP as its own top-level command, separate from
  `clock`. `sntp server` will decide whether it can resolve a hostname or
  needs a raw IP -- untested going into the next session.
- Decided (not yet built): a `networking/` folder for AT-A-GLANCE current
  state -- topology, ACLs, switch/router config, troubleshooting -- separate
  from `runbooks/`, which stays as the dated HISTORY of how it got there.
  Nothing gets deleted; it's a table of contents layered on top.

## 2026-10-29/30 -- Thin clients, OPNsense, audit, SNTP
- Assign hardware roles by what the workload needs: monitoring is
  write-heavy, so it got the t640's real SATA SSD; the firewall barely writes,
  so it got the t655's eMMC-style flash plus the newer BIOS at the edge.
- A security control blocking you on the WRONG machine is doing its job.
  Windows' vulnerable-driver blocklist stopped HP's flasher (amifldrv64.sys)
  on the laptop. Left ON. Solved by reproducing HP's ToolLess steps on the
  target box from Linux instead.
- HP BCU settings files (hpisetup.txt) are UTF-16LE with a BOM. grep sees
  nothing; iconv to UTF-8, edit, convert back, re-add the ff fe BOM.
- After an HP BIOS flash, load F10 defaults before blaming the OS. Both the
  old install and the installer hung after the EFI stub until defaults were applied.
- Install Debian WITH the network cable in. Offline, the installer silently
  skips internet apt sources, the SSH server and NIC config.
- Never connect a fresh firewall to a production network with an interface
  set as LAN. OPNsense LAN = 192.168.1.1 + DHCP server = rogue DHCP on VLAN 1,
  the same network the switch's own reserved address depends on.
- "Not LAN" doesn't mean "no DHCP server." dnsmasq still listened on *:67 with
  leftover ranges. Verify what is LISTENING (sockstat/ss) before plugging in.
- The OPNsense setup wizard reassigned a WAN-only interface back to LAN.
  Recheck interface assignment after the wizard and after every reboot.
- One key per trust zone: a separate homelab SSH key (IdentitiesOnly yes)
  instead of reusing the Hetzner key.
- Records drift. An audit (show access-lists, show interfaces status,
  qm list, ip -br a) found notes saying "not done" for things done weeks ago.
  Check the device, not the notes.
- A 100 Mbps link on a gigabit port: check WHAT is plugged in before blaming
  the cable. It was Mint's Fast-Ethernet-only NIC.
- SNTP's first sync showed a ~5.4-day offset. Every earlier switch log was
  that far off -- unusable for correlating with other devices.

## 2026-11-06 -- t640-mon: syslog, SNMP, host firewall, LibreNMS start
- Firewall BEFORE the app. The web server never had a moment where anything
  but Mint could reach it -- important for software with recent CVEs.
- "Timed out" vs "refused": nftables `drop` gives no answer, so the scanner
  can't even tell the host exists. `reject` would say "refused."
- `ct state established,related accept` is the stateful line: replies to
  connections the box started need no rule of their own.
- Verify by function, not by what the screen shows: the SNMP community line
  displayed mangled after a dropped SSH session but was accepted -- snmpwalk
  proved it.
- Debian's snmpwalk doesn't know names like `system` (MIBs are non-free).
  Use the numeric OID: 1.3.6.1.2.1.1. sysObjectID starting 1.3.6.1.4.1.9 = Cisco.
- Secrets leak in screenshots AND in shell histories. MariaDB keeps typed
  SQL (including IDENTIFIED BY passwords) in ~/.mariadb_history -- delete it.
- Never reuse a secret across systems: the DB password matched the SNMP
  community. One leak would have exposed both. Both changed.
- Two PHP-FPM pools can't share a socket; the second one won't start.
- Check the version against the CVE fix BEFORE going live:
  `git describe --tags --abbrev=0` -> 26.10.0, past 26.2.0 and 26.3.0.
- Test the rotation config before logs exist: `logrotate -d` is a dry run;
  "does not exist -- skipping" just means nothing to rotate yet.

## 2026-11-07 -- LibreNMS live
- Read Validate's suggested fix before running it. Its generic
  `pip3 install -r requirements.txt` fails on Debian 13 (externally managed)
  and would bypass apt security updates. Find WHICH package is missing, then
  install the Debian version (`apt-cache policy python3-<name>`).
- A blank error (`Python3 module issue found: ''`) means the checker itself
  crashed. Run the checker by hand to see the real traceback.
- When splitting a long command into shorter ones, diff the result against the
  original list. python3-setuptools got dropped that way.
- A `#` at the start of a .env line means the setting does nothing. Different
  files, different comment characters: `#` in .env/shell, `;` in php.ini.
- Laravel apps cache config: after editing .env, `php artisan config:clear`.
- Isolate before changing: when the installer said "access denied," test the
  same password with `mysql -u librenms -p` first. Password vs. form typo.
- Avoid ' " \ in passwords that go into SQL statements -- they break quoting.
- Pick ONE scheduler per job. dist/ shipped both a systemd timer and a cron
  version of the same scheduler; running both = double runs.
- `echo $?` = exit code of the last command. 0 = success. How scripts and cron
  know whether something worked.
- LibreNMS 26.x keeps SNMP communities in a credentials store, not per device.

## 2026-11-08 -- SNMP on every host
- LibreNMS records every IP a device has, loopback included. Adding a second
  Linux host as 127.0.0.1 = "duplicate". Add hosts by their real IP.
- `UNCONN` in `ss -ulnp` is normal for UDP -- it's connectionless.
- Agent listening + client timing out = something in between. tcpdump on the
  target shows whether the packet arrives; then check the host firewall.
- A "Docker VM" still had UFW active with default DROP. Check `ufw status` /
  `iptables -S INPUT` before assuming a host has no firewall.
- Same job, three firewalls: nftables `ip saddr X accept`, UFW
  `allow from X to any port 161 proto udp`, firewalld rich rule.
- Replace distro default snmpd.conf files entirely -- they ship a `public` community.
- One community string per device, like passwords.
- RHEL: dnf not apt, vi not nano, firewalld on by default, SELinux denials in
  `ausearch -m avc`. Typos make new files: `vi snmp.conf` created an empty one.
- Updates install kernels; only reboots load them. needrestart says so --
  monitoring uptime (40 days) says so too.
- Discovery (6 h) refreshes what a device IS (name, location, ports);
  polling (5 min) collects numbers. Changed location? Rediscover.
- Cisco CLI: quote values with spaces.
- A switch's CPU graph is flat by design -- the ASIC forwards. Look at ports.

## 2026-11-08/09 -- First alerts, t655 back online
- Alerts that are always red stop being read. Ignore expected-down ports
  (alerting off, polling on) so every alert means something.
- Monitoring finds documentation drift: a "port down" alert proved t640-mon
  was on gi5, not gi6.
- Read an alert rule's logic, not its name. "Windows Disk Usage" had
  os = "windows" and would never fire here.
- A disk rule on "/" doesn't see other mounts or a Proxmox thin pool.
  lvs found a 97.9%-full disk no alert knew about.
- Confirm a firmware update by the version number afterwards. The first
  OPNsense update silently never finished.
- A firewall rule does nothing until Apply. Live View shows the block and
  which rule decided -- read it before changing anything.
- OPNsense anti-lockout follows LAN; with no LAN it sat on WAN and let all of
  VLAN 1 reach the GUI. Test from a device that should be denied.
- Monitoring a host needs ping too: LibreNMS uses ICMP for up/down.
- Keyboard walks (mnbvcxz…) look random but are in every wordlist.
  Generate secrets: openssl rand -hex 16. Placeholder in screenshots.
- Same safe bring-up every time: label (WAN), reality (nothing on :67),
  THEN plug in.

## 2026-11-10 -- Firewall logs centralized, OpenClaw parking plan
- Open the receiving side first: the sender's logs go nowhere until the
  collector's firewall allows them. One nftables set covers several sources.
- Real traffic beats a staged test: within seconds the filterlog showed a
  blocked DHCP request -- proof the rogue-DHCP fix holds.
- Every address on the network should have a name. .213 = my phone.
- "Park" a VM with a clean shutdown, not Hibernate: saved RAM state is tied
  to the hypervisor version and may not resume after months of updates.
- Inventory dependencies before shutting anything down, read-only first.
  The one real dependency (blog deploys) wasn't obvious.
- vzdump honors backup=0 per disk -- a "full" backup may not be full.
- Moving a credential to a new host = issue a new scoped token, revoke the old.

## 2026-11-11 -- Maintenance window, boot order
- Copies before changes: a snapshot on the same disk is a rollback point,
  not a backup. The backup is the copy that lives somewhere else.
- A Proxmox snapshot is a thin volume. It "promises" the disk's size but only
  grows when the disk changes -- nearly free on a stopped VM.
- Grow a disk outside in: virtual disk -> partition -> PV -> LV + filesystem.
  Skip a layer and the space is invisible above it. XFS never shrinks.
- RAM handed to one VM is RAM another VM can't have back. 12 + 6 > 16.
- On Proxmox: apt full-upgrade, then reboot -- kernels load only at boot.
- Detach an ISO before deleting it, or the VM won't start next boot.
- Read BootCurrent, not just BootOrder. The order you see afterwards may
  already be "repaired" -- shim's fallback re-creates the boot entry.
- PXE first means an unattended reboot never comes back. Fix it in the
  OS AND the BIOS, then prove it with a watched reboot.

## 2026-11-11 -- Backups audited, boot fixed, alerts on the phone, Beryl
- Audit backups by listing the files, not by trusting the job. The folder
  held only VM 100 dumps: Hermes had never been backed up nightly.
- A task log is not a backup. Check the file type and size: a real
  Proxmox backup is a .vma.zst of several GB, on another machine.
- Read the offsite script: "newest dump of any VM" decides what survives.
- Lenovo BIOS sorts the boot order by device GROUP. efibootmgr can't
  out-rank a Network group that sits first -- exclude it in the BIOS.
- read -s VAR keeps a secret off the screen AND out of history, and the
  command that uses ${VAR} can be repeated with the up arrow.
- A transport "Test" proves delivery, not alerting. Only a real fault
  (cable pulled) proves rule -> notification.
- LibreNMS 26.x: rule -> OPERATION -> transport. No operation = alert
  raised, nothing sent. Check the docs for YOUR version.
- One bot per job. Revoke exposed tokens instead of reusing the bot.
- Stock OpenWrt snmpd: public from anywhere, a read-WRITE community,
  IPv6 copies of both, listening on WAN. Stop it right after install.
- uci stages changes until commit -- same idea as Apply on a firewall.
- Test the old door is shut: -c public must time out.
- An alert minutes after adding a device is the FIRST LOOK, not a new fault.
- Routers have one Wi-Fi client per radio (apcli0 = 2.4, apclix0 = 5).
  Confirm WHICH interface carries a link before calling it dead -- and
  check the GUI too. I misread an idle radio as a dead backup WAN.
- logread = OpenWrt's RAM log; it holds history before syslog exists.
- DE-AUTH "from STA" = the client left. A 9-minute cycle = power saving.
- The forwarder logs itself: "Logread connected to <ip>:514" is the proof.

## 2026-11-12 -- Phase 1 build: VLAN 20 behind OPNsense
- Build the risky thing where nothing lives yet. VLAN 20 was empty, so
  every step could be undone without touching anything in use.
- Read the current state before writing the change: gi5 was already a
  trunk. The docs said access. Commands beat docs.
- Hand off an IP: remove it from the old owner first, then add it to the
  new one. Same address, different device behind it, clients don't notice.
- Don't save the switch config until the change is proven -- a reboot
  is then a free rollback.
- Delete rules nobody wrote. "Defunct" rules wait for their interface.
- dnsmasq with no interface selected listens on ALL interfaces. Its own
  help text says so. Always pick the interface.
- Read the action icon, not the description. "Internet only" was a Block.
- Third octet = VLAN number. A log line tells you the network at a glance.
- Leave the low addresses for static hosts; give DHCP a recognisable range.
- show running-config prints secrets. Don't photograph it.
- NAT at the firewall makes the old return route on the Beryl stale.- Do the backup math: dump size x (keep-last + 1), because vzdump writes
  the new dump before pruning. 16.8 GB x 4 would have filled the host.
- First fstrim after boot reports ALL free space. Prove it with lvs Data%.
- Check the timezone on every box. "02:00" on Proxmox was 8 PM local.

## 2026-11-13 -- Phase 1 proven, first red/blue exercise
- A blocked attack is invisible if the device that blocked it doesn't log.
  The switch ACL ate a whole nmap sweep: attacker blind, defender blind.
- Do the math on the log count: 2048 = 256 hosts x 4 probes x 2 tries.
  The logs describe the attacker's tool.
- Segmentation protects only what's behind it. Lab attacker saw 0 hosts;
  home-Wi-Fi attacker saw everything and the firewall saw nothing.
- Two interfaces up = Linux picks one route. Check with ip route get <ip>.
- Identify hardware from dmesg/lsusb: the "RTL8153" adapter was an ASIX AX88179B.
- On battery, USB power saving can kill a USB NIC. Lab on the charger.
- Correlate in UTC. Attacker at -10:00, defender at -06:00, same 07:37Z.

## 2026-11-13 -- Suricata IDS on the lab
- An empty alert list proves nothing until the test itself is proven.
  testmynids.org had expired -- the test never sent the signature.
- Make your own trigger: send the exact text the rule matches, over http.
- IDS mode = alert, not drop. Watch first; enforce later.
- An alert in the GUI isn't centralized until syslog output is on AND applied.
- The firewall logs who looked at the alerts (configd "query suricata alerts").
- Read warnings: "syslog output deprecated" = a future update stops forwarding.
- Rules have a direction. An inbound scan rule is blind to an outbound scan.
- Logs on the collector should be 0640, not world-readable.- A service reads its config at start. Edit the env file -> restart it.
- Bash treats a wrong field/variable name silently; the API rejects it.
  Log the API's reply: "message text is empty" pointed at text_id= vs text=.
- Debug a pipeline one layer at a time: process -> log line -> filter ->
  delivery -> the exact request.

## 2026-11-13 -- Locked logs, sandboxed watcher
- Group membership, not open permissions: logs 0640 root:adm, add yourself to adm.
- Validate before restart (rsyslogd -N1). A dead syslog server loses UDP logs.
- A service that handles attacker-controlled text shouldn't run as root.
- systemd-analyze security turns hardening into a number: 9.6 -> 8.5 -> 1.7.
- Tighten, then TEST. A low score that breaks the service is worth nothing.
- Exit root shells when done.

## 2026-11-13 -- pve-node1 to 64 GB, OpenClaw back
- Know where the slots are before you open it: M720q RAM + M.2 are on the BOTTOM.
- Beeps before video = no usable memory. Reseat before blaming the stick or BIOS.
- One stick in the primary slot answers "is it the BIOS?" in one boot.
- Don't do an upgrade you haven't proven you need: the BIOS update was skipped.
- Rated speed != running speed. The CPU caps it (i5-8400T = 2666).
- Check pgrep vzdump before a planned shutdown.
- A "Finished" backup can still carry a warning: guest fs freeze failed.
- dmidecode before AND after. The baseline makes the result proof.
- KVM reserves each VM's full RAM at start: allocations decide headroom.

## 2026-11-15 -- Beryl 4.11, servers behind the firewall (Phase 3)
- uci indexes shift after a delete. Delete once, then re-read.
- GL.iNet "Keep Settings" keeps /etc/config, not packages: snmpd had to be reinstalled.
- The router's own upgrade page was ahead of the vendor's status page.
- "Last login" is the PREVIOUS login. Name every address you find.
- Take over the gateway IP instead of renumbering: zero changes inside the servers.
- Build the new interface disabled while another device owns the IP.
- Read the saved rule list: 3 of 8 new rules were wrong. A broad Pass above a Block cancels it.
- A UDP traceroute that dies at the firewall is proof the rules work. Use -I.
- EUI-64 puts the MAC in the IPv6 link-local address. Proof, and also identifying.

## 2026-11-15 -- memtest, RAM moves, snmpd boot race
- One memtest pass with 0 errors is the bar. It loops forever: stop it yourself.
- memtest finds the keyboard once, at start. Don't swap it mid-test.
- Secure Boot blocks unsigned tools (bad shim signature). Off for the test, then back on.
- Look up the hardware before opening it: t640 RAM is under the big perforated cover.
- Integrated graphics borrow RAM: 12 GB installed, 9.6 GiB visible.
- Enabled != comes back after reboot. snmpd bound to one IP lost the race with DHCP.
- Restart=on-failure is the safety net. Reboot and read journalctl -b to prove it.
- No dmidecode on OPNsense (FreeBSD): dmesg.boot / sysctl hw.physmem. No one-off packages on the firewall.

## 2026-11-15 -- Suricata on servers, OpenClaw retired, silent backup failure, Wazuh live
- Encrypted tunnel traffic hides web attacks from Suricata: watch for a compromised server's behavior instead.
- Match every alert to a cause; the ones that don't fit are the ones to investigate.
- A full thin pool freezes every VM. Check lvs Data% before adding a big disk.
- Deleting a VM leaves its backups behind (and the secrets inside them).
- A backup that fails silently isn't a backup. List the archives, not the logs. Retention needs room for one more dump.
- "broken pipe" after a write error usually means the disk filled up mid-write.
- Read the file name before downloading (server vs desktop, .iso vs .torrent). Verify the checksum.
- Ubuntu's installer LVM uses half the disk by default. Resize ubuntu-lv.
- Never photograph a password. If it happens, rotate it.
- Generated install commands assume a full distro: Proxmox has no sudo or lsb-release.
- A failed package setup can leave MANAGER_IP in ossec.conf. Check the config before blaming the network.

## 2026-11-16 → 19 -- printer foothold, command as admin, t640 agent, Hermes disk
- A foothold is realistic only where a real one would be. Then measure what it reaches and what sees it.
- Some devices can't do private read-only SNMP. Document the risk; don't enable write.
- An alias is one lock. nftables and nginx allow-lists are separate locks.
- 403 from the web server = the network path is fine.
- Check <address> in ossec.conf before blaming the network. Restart the agent after.
- "The dashboard is broken" can be the client. Try a second machine.
- growpart needs /tmp: TMPDIR=/dev/shm on a full root. "NOCHANGE" can mean it already worked; partx -u.
- A DHCP address names a device only at a point in time. Re-check, then reserve.

## 2026-11-19 → 21 -- second silent backup failure, Proxmox Backup Server
- On a VM, deleted files still count until TRIM: fstrim -av in the guest shrinks the next dump.
- vzdump "92 GiB" = virtual size read; empty blocks are skipped. The archive was 18 GB.
- Read the file list, not just df, before deciding something was deleted.
- Fixing the same failure twice means fixing the wrong thing. A backup on the same disk isn't a backup.
- Check what depends on a job before changing it (the R2 upload read the local dumps).
- Backup clients get a token that can't delete. Permission dialogs default to NoAccess: choose on purpose.
- Check which machine the prompt is on: pvesm is Proxmox VE, not PBS.
- Kali on 100.x = apartment Wi-Fi, not my network. ip -br a first.

## 2026-11-21 → 22 -- Mint to command, MAC scrub
- Search before trusting a todo list: "2 files with MACs" was 7, including geolocatable Wi-Fi BSSIDs.
- Inventory first, then sort: copy, re-download, retire.
- Don't copy private keys between machines. One key per machine; retiring a machine = removing one key.
- >> appends, > replaces. On authorized_keys the difference is a lockout.
- A checksum file can store an absolute path: "FAILED open or read" can be the path, not the data.
- Quote remote wildcards so the remote side expands them. rsync is safe to re-run.
- Config files outlive accounts (the sg300 shortcut still said cisco).
- Old drives get wiped (nwipe), not just reinstalled, before reuse.

## 2026-11-22 -- backup alerts to phone, first PBS numbers
- An estimate from one day of data is noise ("19h until full"). Read real usage and per-night change.
- Incremental (dirty-bitmap) backups read only changed blocks: 1.4 GiB of 60, 97% reused, 7 s.
- Check memory inside the guest: host graphs count cache. "available" is what matters.
- Don't upgrade a SIEM's OS past what the SIEM supports.
- "Notified" isn't "read": the backups had been mailing root all along. Find where notifications go.
- Alert on failures only. Keep secrets out of URLs. Failure alerts can't see a job that never ran.

## 2026-11-22 -- Mint retired, key-only SSH, command in Wazuh
- Test every access change from a second session; know the rollback first.
- Remove access from the outside in: the alias last, from a machine that stays in it.
- List keys by comment, not content: awk '{print NR": "$1" … "$NF}' ~/.ssh/authorized_keys
- Drop-in sshd files beat editing vendor configs; the first value wins, so name the file to be read first (00-/10-).
- sshd -T shows what's in effect. Prove the negative: ssh -o PubkeyAuthentication=no must be refused.
- Compare a working machine with a broken one: same agent, log file vs journald, isolates the cause.

## 2026-11-23 → 25 -- firewall, Suricata and Windows into Wazuh
- Check whether the data is already there before adding config to collect it.
- Back up before every edit: an XML typo stopped an agent; the backup fixed it in seconds.
- A signature matches bytes on the wire, not a website: curl -d 'uid=0(root)' http://example.com replaced a dead test site.
- An IDS only sees traffic that crosses it. Check the client's path (ip -br a) before blaming the rules.
- Turn off what lets the SIEM command the firewall (remote commands, active response).
- Collect on purpose: high-volume logs already stored elsewhere stay out.

## 2026-11-25 → 29 -- Beryl key-only, PBS retention corrected, catch-up
- Size backup retention from measured nightly change × snapshots kept, against the real datastore. Defaults filled PBS to 70%.
- One day of data predicts nothing; measure a week.
- GC frees nothing for 24 h after a prune: "Removed 0 B" right away is normal.
- Read before you silence: a level-7 "hidden files" alert was a FAT EFI partition.
- Embedded routers keep SSH settings elsewhere (Dropbear/UCI); firmware upgrades can undo them.
- With a CUPS server that has the driver, clients send raw.
- Write down side-chat work so the repo matches reality.

## 2026-12-01 -- command moved live from HDD to NVMe
- Photograph the board before buying parts: command had a native M.2 slot (CN1900 "SSD"); the daughterboard I bought wasn't needed.
- A ~12-wire ribbon carries SATA, not PCIe NVMe.
- rsync -aAXHx + a separate copy of /boot/efi migrates a live install; pull UUIDs from findmnt/blkid into sed, never type them.
- rsync's % is meaningless while it's still discovering files; compare df on both sides.
- HP firmware reset efibootmgr's boot order on every reboot; setting it in the BIOS stuck.

## 2026-12-02 -- PBS full, Mac drive imaged, second datastore
- A datastore on the OS disk fills the OS too: 100% datastore = 100% root. Keep backup data on its own disk.
- Image before you wipe anything that might hold someone's data; dd inside tmux, check if=/of= twice.
- conv=sync pads the last block: a GPT size mismatch on an image can be padding. Truncate to the exact disk size.
- PBS token rights = token ACL ∩ user ACL. A new datastore needs the role for the user AND the token.
- pvesm add pbs needs --password to test the login; read secrets into variables, never onto the screen.

## 2026-12-04 -- second NVMe in the M720q through the PCIe riser
- Look up how others did the exact install before opening the case; the documented order would have saved an evening.
- M720q riser: card into the riser first, then riser + card into the board as one unit. The DisplayPort module and the 2.5" bay give way.
- An x4 card in an x16 slot is normal: it sits at the keyed end of the slot.
- Riser-kit brackets are made for 4-port NICs; check yours against your card.
- A new NVMe can rename the old one (nvme0 ↔ nvme1). Pick disks by model in the UI, never wipe by name from memory.

## 2026-12-04 -- restore test passed, old datastore deleted
- A backup isn't proven until it boots: restore to a new VMID, on other storage, NIC disconnected (link_down=1).
- Unique ☑ gives new MACs, but static in-guest IPs still clash; the disconnected NIC is the safety.
- Restores copy the config, onboot included.
- Delete an old datastore in order: client storage entry → its jobs → the datastore (--destroy-data).

## 2026-12-05 -- Wazuh disk doubled, patching, first vulnerability review
- Count unique CVEs per machine and package before reacting: 76,000 findings were 55 unique criticals.
- A scanner's critical list and `apt list --upgradable` answer different questions; check both.
- Proxmox: `apt full-upgrade`, then check any USB datastore mounted before the next backup.
- An nmap sweep from a home device is the honest segmentation test: every server port filtered.
- Old network gear is often the weakest link: HTTP-only admin, decade-old firmware.

## 2026-12-15 -- Wazuh tuned, real visitor IPs, level 10+ to my phone
- Measure before tuning: 231k alerts in 11 days were mostly 2 problems I'd never have guessed.
- Group alerts by rule ID, not description: per-CVE descriptions hid 61,000 alerts.
- A huge count can be one problem repeating: 154,000 "disk full" alerts were one full disk logging every few seconds.
- Not every noisy alert is a false positive; sometimes the fix is the machine, not the rule.
- Behind a Cloudflare tunnel every visitor is 127.0.0.1 until the web server logs CF-Connecting-IP (mod_remoteip, %a), and trusts it only from localhost.
- A phone alert should mean "act now": CVEs with no fix go to level 7 and come back when a patch ships.
- sudo + globs: the shell expands * before sudo runs, as the user who can't read the folder.
- Telegram 404 = broken URL (often an empty variable); 401 = wrong token.
- Vulnerability Detection counts package rows, not holes: one kernel CVE × sub-packages × installed kernels. Removing old kernels took the inventory from 133k to 51k.
- Rule 204 (agent queue flooded) = dropped events. Windows floods at boot; raise client_buffer queue_size/events_per_second instead of silencing it.
- `apt upgrade` never changes the Ubuntu release (`do-release-upgrade` does); `apt-mark hold` pins Wazuh's packages.

## 2026-12-17 -- secrets scan triaged, the IP in my phone alerts, backups off the root disk
- Read alerts from different tools as one timeline: a disk warning, a backup failure and a recovery minutes apart were one cause.
- Keep-last 1 still needs room for two backups while the new one is written.
- LVM-thin storage holds VM disks only; for backups, carve a thin volume, format it, add it as `dir` storage.
- Use `--is_mountpoint yes` on backup storage that lives on a mount: if it isn't mounted, Proxmox refuses instead of filling the root disk.
- Before moving a job, check what reads its output (the R2 script had the old folder hard-coded).
- After a scan, the question is what the server handed out: count the status codes, then look at every 200.
- Put what's needed to triage into the alert: the IP was always in the alert data, just not in the message.
- Traffic through a Cloudflare tunnel never reaches the firewall inbound; block scanners by pattern at the edge.

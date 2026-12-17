# Proxmox Host: John

## 1. Goal

I run Proxmox VE as a home hypervisor so I can build and break virtual machines in a safe environment. It’s how I’m learning how operating systems, networks and servers work in practice, and it’s building the hands-on skills I need for an IT career. It’s also just a lot of fun.


## 2. Environment

| Item | Value |
|---|---|
| Hostname | John |
| Proxmox VE version | pve-manager/9.2.21 |
| Hardware | Dell OptiPlex 7090 |
| CPU | 11th Gen Intel(R) Core(TM) i5-11500T 6 Core |
| RAM | 32 GB |
| Boot disk | BC711 NVMe SK hynix 256GB |
| Management IP | 192.168.0.50 |
| Gateway | 192.168.0.1 |
| DNS server | 100.100.100.100 |
| Web UI | https://192.168.0.50:8006 |
| Install date | 26-08-2026 |

## 3. Steps taken

> Write your own steps in order. Include the commands or menu paths you actually used.

1. **Prepared the installer:** <ISO version, tool used to make the USB, e.g. Rufus or balenaEtcher>
2. **BIOS/UEFI settings:** <virtualisation enabled (Intel VT-x / AMD-V), boot order, anything else you changed>
3. **Installed Proxmox VE:** <filesystem chosen (ext4/ZFS), hostname, IP, gateway, DNS>
4. **First login:** <how you reached the web UI, certificate warning accepted>
5. **Updated the host:** <repositories used (e.g. no-subscription), update commands, reboot>
6. **Configured networking:** <see section 5>
7. **Added storage and uploaded ISOs:** <see section 6>


## 5. Network configuration

| Item | Value |
|---|---|
| Bridge | vmbr0 |
| Bridge port (physical NIC) | nic0 |
| Bridge address | 192.168.0.50/24 |
| Gateway | 192.168.0.1 |
| VLANs | None |
| Isolated bridge | vmbr1 (no bridge port, no host IP), created 20-11-2026 for the honeypot lab; carries the trap NIC of VM 101 and VM 102 (kali) |


## 6. Storage

| Storage ID | Type | Status | Used for | Total | Used | Available | Usage |
|---|---|---|---|---|---|---|---|
| local | dir | active | ISO images, backups, container templates | 67.7 GiB | 10.9 GiB | 53.3 GiB | 16.12% |
| local-lvm | lvmthin | active | VM disks | 141.2 GiB | 10.7 GiB | 130.5 GiB | 7.56% |


## 7. Virtual machines on this host

| VM ID | Name | OS | Role | IP | Doc |
|---|---|---|---|---|---|
| 100 | DC01 | Windows Server 2022 Standard Evaluation | AD DS + DNS (lab.local) | 192.168.0.10 | [02-ad-dc01.md](02-ad-dc01.md) |
| 101 | honeypot | Ubuntu Server 24.04.3 LTS | Honeypot lab (Cowrie + Python honeypots) | DHCP (admin NIC) | [03-honeypot.md](03-honeypot.md) |
| 102 | kali | Kali Linux (amd64) | Attacker VM for the honeypot lab (isolated on vmbr1, no gateway) | 10.10.10.20 on vmbr1 (static) | [03-honeypot.md](03-honeypot.md) |

**Start at boot:** on for VM 100 (DC01), off for VM 101 and 102. I tested it on 18-12-2026 by rebooting John: DC01 started by itself.

**Remote access:** IPv4 and IPv6 forwarding are enabled on John so it can pass traffic from my private VPN to the home LAN. See the [remote access runbook](runbooks/remote-access.md).

## 8. Snapshots and backups

| VM | Snapshot | Taken | Why |
|---|---|---|---|
| 100 DC01 | pre-lockout-policy | 19-11-2026 | Before changing the account lockout policy |
| 100 DC01 | pre-honeypot-lab | 20-11-2026 | Before starting the honeypot lab (no RAM) |
| 101 honeypot | clean-base | 20-11-2026 | Hardened base: updated, firewall on, SSH on 22222, Docker installed, trap NIC added (no RAM) |
| 101 honeypot | cowrie-running | 25-11-2026 | Cowrie honeypot running in Docker on the trap NIC and logging |
| 101 honeypot | pre-attack-tests | 30-11-2026 | Before the first attacks from Kali, Cowrie running (no RAM) |
| 101 honeypot | minipot-running | 09-12-2026 | My SSH and HTTP honeypots running as services |
| 101 honeypot | pre-final-run | 17-12-2026 | Before the final attack run (no RAM) |
| 102 kali | clean-isolated | 30-11-2026 | Kali installed and updated, moved to vmbr1 only with a static address (no RAM) |

No scheduled backups yet.

## Changelog for this page

| Date | Change |
|---|---|
| 19-10-2026 | Created page |
| 20-11-2026 | Added isolated bridge vmbr1; recorded snapshots |
| 20-11-2026 | Recorded VM 101 snapshot clean-base |
| 25-11-2026 | Recorded VM 101 snapshot cowrie-running |
| 26-11-2026 | Added VM 102 (kali) to the VM table |
| 30-11-2026 | Recorded snapshots pre-attack-tests (VM 101) and clean-isolated (VM 102); updated the VM 102 row and the vmbr1 row |
| 17-12-2026 | Recorded VM 101 snapshots minipot-running and pre-final-run |
| 18-12-2026 | Filled in the DC01 row; recorded start at boot, the reboot test and IP forwarding |

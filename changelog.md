# Changelog

| Date | Change |
|---|---|
| 18-12-2026 | Set DC01 to start at boot and rebooted John to check the lab comes back by itself |
| 18-12-2026 | Advertised the home LAN to my private VPN and set up SSH on DC01; updated the remote access runbook |
| 18-12-2026 | Fixed DC01's IP address (192.168.1.10 to 192.168.0.10) and re-registered its DNS records |
| 18-12-2026 | Tested remote access to the Proxmox web UI from my phone on mobile data, disabled key expiry on the host and wrote a remote access runbook |
| 17-12-2026 | Ran the final attack on the honeypot lab with a packet capture: the detection rule raised one alert for each of the two hydra runs and none for two HTTP form posts. Added the chart, a Wireshark screenshot and the Week 2 and 3 write-up to the honeypot page |
| 15-12-2026 | Added the brute-force detection rule (5 failed logins from one address in 60 seconds), a chart and a MITRE ATT&CK mapping |
| 11-12-2026 | Wrote a parser that reads the Cowrie and honeypot logs together and checked its counts against jq |
| 10-12-2026 | Attacked my honeypots and Cowrie with the same tools and compared what each one logged |
| 09-12-2026 | Deployed my SSH and HTTP honeypots to VM 101 as systemd services, allowed them through ufw on the trap card only, and took snapshot minipot-running |
| 02-12-2026 | Started my own Python honeypot: a JSON logger, a TCP listener and an SSH pot that records credentials |
| 01-12-2026 | Counted the Cowrie log with jq: 8 failed logins, all from Kali (two manual, six from hydra), 15 connections in total, one fake-shell session with 7 commands. Found that Cowrie rotates its log every day at midnight UTC, so one file is only one day; copied the whole log folder. Problems met: the earlier tests were in a dated file, and scp from the Mac timed out because the Mac was off the home network |
| 30-11-2026 | Updated the honeypot page, README and Proxmox page for Session 4: steps, results, snapshots and four new problems |
| 30-11-2026 | Ran nmap, hydra and a fake-shell session from Kali and read the evidence with jq. Cowrie logs the real source address (10.10.10.20); hydra's six failures arrived within about a second; nmap leaves a connection with no client-version event. Problems met: nmap needs -n on a network with no DNS, a shortened docker cp path, and a console typo that broke a jq command |
| 30-11-2026 | Installed Kali (VM 102), moved it to vmbr1 only with a static address and no gateway, and proved isolation (the honeypot answers, a home-LAN address does not). Took snapshots clean-isolated (Kali) and pre-attack-tests (VM 101). Problem met: ssh said "Network is unreachable" until the interface had an address |
| 26-11-2026 | Created VM 102 (kali) for the honeypot lab. My first ISO was the arm64 build and would not boot on the Intel host, so I replaced it with the amd64 installer. Install not finished yet |
| 26-11-2026 | Tested a rejected login and fake-shell commands against Cowrie from the VM, copied the log out and confirmed the field names. Event types now seen include cowrie.login.failed and cowrie.command.input. Timestamps are in UTC |
| 25-11-2026 | Rewrote the honeypot page so it can be followed from scratch: added a status box, design diagram, the Cowrie steps, the login rules, a larger problems table, next steps, safety rules and a glossary. Filled in the README network diagram |
| 25-11-2026 | Started Cowrie 3.1.8 in Docker on the honeypot VM, published only on the trap address (10.10.10.10:22), read its log with jq, and took snapshot cowrie-running. Problems met: the image has no find, docker export hides volumes, docker logs shows no events, and a client config file made ssh on the VM use port 22222 |
| 20-11-2026 | This repo is public, so I removed the honeypot's admin IP and login-method details from the docs; admin addresses are kept in my private notes only |
| 20-11-2026 | Hardened VM 101: updates, Docker and tools, root volume extended, SSH moved to port 22222, ufw enabled, trap NIC (ens19, 10.10.10.10/24) added on vmbr1, snapshot clean-base taken |
| 20-11-2026 | Created VM 101 (honeypot, Ubuntu Server 24.04.3 LTS) on vmbr0 for the honeypot lab; not hardened yet |
| 20-11-2026 | Created isolated bridge vmbr1 (no ports, no IP) and took DC01 snapshot pre-honeypot-lab for the honeypot lab |
| 19-11-2026 | Configured account lockout policy (5 attempts, 15 min lockout) in the Default Domain Policy and tested with a throwaway user |
| 19-11-2026 | Unlocked an account and reset a password for a throwaway user, and wrote the unlock and reset runbooks |
| 19-11-2026 | Created test security group SG-Lab-Tester, added and removed a test user (GUI and PowerShell), and wrote the add-user-to-group runbook |
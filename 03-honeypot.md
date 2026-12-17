# Honeypot Lab

> **Status (17-12-2026): all three weeks built and tested.** The isolated network, Cowrie, the Kali attacker VM, my own SSH and HTTP honeypots, the log parser, the detection rule and the final attack run with a packet capture are done. See [section 8](#8-where-this-project-stands-and-whats-next).

## 1. Goal

I'm building an isolated honeypot network in the Proxmox lab, attacking it from my own Kali VM, and detecting and reporting on what it records. I built it in three stages: Week 1 builds the lab and runs Cowrie, Week 2 builds my own honeypot in Python, Week 3 adds detection, analysis and a report.

**What is a honeypot?** A decoy computer that looks like a real target but has no real use. Nothing legitimate should ever connect to it, so every connection is suspicious, and everything an attacker tries gets logged. Security teams use honeypots to learn attacker addresses, passwords and commands.

**What is Cowrie?** An open-source "medium interaction" SSH honeypot. It accepts logins, shows a fake Linux shell and records every command typed, but nothing typed there runs on the real machine.

## 2. Design

```
 Home LAN (vmbr0) ───────────────────────────────┐
                                                 │ admin only: real SSH on port 22222
 Proxmox host "John"                             │
   ├─ DC01 (vmbr0)                               │
   ├─ VM 101 "honeypot"                          │
   │     ├─ ens18 (vmbr0)  admin NIC ────────────┘
   │     └─ ens19 (vmbr1)  trap NIC 10.10.10.10  <- Cowrie on port 22 (Docker), my SSH pot on 2223, my HTTP pot on 8080
   └─ VM 102 "kali"
         └─ vmbr1 only, 10.10.10.20
 vmbr1 = isolated bridge: no physical port and no address on the host,
         so machines on it cannot reach the home LAN or the internet
```

One VM runs two different SSH servers on purpose:

| Port | Network card | Server | Purpose |
|---|---|---|---|
| 22222 | admin NIC (`ens18`) | the real OpenSSH server | how I manage the VM |
| 22 | trap NIC (`ens19`, `10.10.10.10`) | Cowrie, the fake one, in Docker | what attackers will find |
| 2223 | trap NIC | my own Python SSH honeypot | records usernames and passwords, never lets anyone in |
| 8080 | trap NIC | my own Python HTTP honeypot | fake router login page |

## 3. Environment

| Item | Value |
|---|---|
| Isolated bridge | vmbr1 (no bridge port, no host IP) |
| Honeypot VM | ID 101, `honeypot`, Ubuntu Server 24.04.3 LTS, 2 vCPU, 2 GB RAM, 20 GB disk on local-lvm (root volume extended to 18 GB) |
| Admin NIC | ens18 on vmbr0, DHCP on the home LAN (address not recorded here; no router reservation yet) |
| Trap NIC | ens19 on vmbr1, static 10.10.10.10/24 (`/etc/netplan/60-trap.yaml`) |
| Real SSH | port 22222, set through an `ssh.socket` override |
| Firewall | ufw: deny incoming, allow outgoing, allow 22222/tcp in on ens18, and 2223/tcp and 8080/tcp in on ens19 to 10.10.10.10 |
| Honeypot software | Cowrie 3.1.8 (`cowrie/cowrie:latest`) in Docker, container `cowrie`, published only on `10.10.10.10:22` |
| Installed | docker.io, qemu-guest-agent, ufw, jq, tcpdump, python3-venv |
| My honeypots | Python 3.12.3 with paramiko 5.1.0, run by two systemd units (`minipot-ssh`, `minipot-http`), one JSON log `honeypot.json` |
| Snapshots | `clean-base` (20-11-2026), `cowrie-running` (25-11-2026), `pre-attack-tests` (30-11-2026), `minipot-running` (09-12-2026), `pre-final-run` (17-12-2026) |
| Kali VM | ID 102, `kali`, Kali Linux (amd64 installer, Xfce desktop, default tool set), 2 vCPU, 4 GB RAM, 40 GB disk on local-lvm. Installed on `vmbr0`, then moved to `vmbr1` only with a static address 10.10.10.20/24 and no default gateway. Snapshot `clean-isolated` (30-11-2026) |

## 4. Steps taken

Run the commands in steps 4 onward **on the honeypot VM**, not on your own computer, unless a step says it runs on **Kali**. Check the prompt before pasting.

### Session 1 and 2 (20-11-2026): the lab and a hardened VM

1. **Isolated bridge:** created `vmbr1` under Datacenter -> John -> System -> Network with no bridge port and no IP, then applied the configuration.
2. **Snapshot:** took a snapshot of DC01 called `pre-honeypot-lab` (no RAM) before starting.
3. **Honeypot VM:** created VM 101 on `vmbr0` (it needs the internet for updates and Docker), installed Ubuntu Server 24.04.3 LTS with OpenSSH server, then set the CD/DVD drive to no media.
4. **Updates and tools:** upgraded all packages, installed `qemu-guest-agent docker.io ufw jq tcpdump python3-venv`, checked Docker with `hello-world`, and extended the root volume with `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv`.
5. **Real SSH moved to port 22222:** on Ubuntu 24.04 the port is owned by `ssh.socket`, so I added `/etc/systemd/system/ssh.socket.d/override.conf`:
```ini
[Socket]
ListenStream=
ListenStream=0.0.0.0:22222
ListenStream=[::]:22222
```
   then ran `sudo systemctl daemon-reload` and `sudo systemctl restart ssh.socket`. IPv4 and IPv6 need separate lines, otherwise IPv4 clients are refused. Keep the first SSH session open until a second one works on the new port.
6. **Firewall:**
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on ens18 to any port 22222 proto tcp
sudo ufw enable
```
7. **Trap NIC:** added a second network device on `vmbr1` in Proxmox (VirtIO), then gave it a static address in `/etc/netplan/60-trap.yaml` (`ens19: addresses: [10.10.10.10/24]`, file mode 600) and ran `sudo netplan apply`.
8. **Snapshot:** took `clean-base` of VM 101 as the restore point for a hardened base.

### Session 3 (25-11-2026): Cowrie

9. **Started Cowrie**, published only on the trap address:
```bash
sudo docker run -d --name cowrie --restart unless-stopped \
  --log-opt max-size=10m --log-opt max-file=3 \
  -p 10.10.10.10:22:2222 cowrie/cowrie:latest
sudo ss -tlnp | grep -E ':22\b'
sudo docker ps
```
   - Cowrie listens on port 2222 inside the container; Docker maps `10.10.10.10:22` to it.
   - The address in `-p` matters: **Docker's published ports bypass ufw**, so the bind address is the real control. Binding to `10.10.10.10` keeps Cowrie off the admin NIC.
   - Expected result: one line showing `10.10.10.10:22` owned by `docker-proxy`, nothing on `0.0.0.0:22`, and `docker ps` showing `Up`. `--restart unless-stopped` brings it back after a VM reboot.
10. **Which logins Cowrie accepts.** There is no `userdb.txt`, so Cowrie uses its built-in defaults, which match `userdb.example` (copy it out to read it: `sudo docker cp cowrie:/cowrie/cowrie-git/src/cowrie/data/etc/userdb.example ./userdb-copy.txt`). Rules are read top to bottom and the first match wins:

    | Rule | Meaning |
    |---|---|
    | `root:x:!root`, `root:x:!123456`, `root:x:!/honeypot/i` | `root` is **rejected** with the passwords `root`, `123456`, or anything containing "honeypot" (case-insensitive) |
    | `root:x:*` | `root` is accepted with any other password |
    | `tomcat:x:*`, `oracle:x:*` | those users are accepted with any password |
    | `*:x:somepassword`, `*:x:*` | any username with any password is accepted |

    I predicted that `root` with a made-up password would be accepted, then tested it (step 12). It was.
11. **Where the log is and how to copy it out.** Events are written **only** to `cowrie.json` (one JSON object per line); `docker logs cowrie` shows start-up lines and nothing else. The file is `/cowrie/cowrie-git/var/log/cowrie/cowrie.json` inside the container, in an anonymous Docker volume. Copy it out and read it:
```bash
sudo docker cp cowrie:/cowrie/cowrie-git/var/log/cowrie/cowrie.json ~/cowrie.json
sudo chown "$USER": ~/cowrie.json
jq -r '[.timestamp, .eventid, .src_ip, .username, .password, .input] | map(. // "") | join("  ")' ~/cowrie.json
```
    Copy the log out **before** ever removing the container: a new container starts with a new, empty log volume.
    Cowrie also starts a new `cowrie.json` every day (at midnight UTC) and renames the old one `cowrie.json.YYYY-MM-DD`, so one file holds only one day. To get everything, copy the whole folder and read all the files at once:
```bash
sudo docker cp cowrie:/cowrie/cowrie-git/var/log/cowrie ~/cowrie-logs
sudo chown -R "$USER": ~/cowrie-logs
cat ~/cowrie-logs/cowrie.json* | jq -r 'select(.eventid=="cowrie.session.connect") | .src_ip' | sort | uniq -c
```
12. **First test, from the VM itself.** `ssh -p 22 root@10.10.10.10` (the `-p 22` is needed, see problem 11 in section 7), a made-up password, then `exit`. Result and log contents are in section 5.
13. **Snapshot:** took `cowrie-running` of VM 101.

### Session 4 (26-11-2026 and 30-11-2026): checking the log, Kali, isolation and the first attacks

14. **Rejected login and fake-shell commands, from the VM itself.** `ssh -p 22 root@10.10.10.10`. First try: `root` with `123456` (predicted: rejected). Second try: a made-up password (predicted: accepted). Then in the fake shell: `uname -a`, `ls`, `cat /etc/passwd`, `exit`. Both predictions were right. I copied the log out and read it with the commands from step 11. Results are in section 5.
15. **Kali VM created (VM 102):** 2 vCPU, 4 GB RAM, 40 GB disk, network on `vmbr0` for the install, Kali installer ISO in the CD/DVD drive. My first ISO was the wrong build (arm64), see problem 13. I replaced it with the amd64 installer and installed it on 30-11-2026 (step 16).

16. **Installed Kali (VM 102).** Booted the amd64 installer, chose Graphical install and accepted the defaults except: hostname `kali`, a non-root user with a throwaway lab password, guided partitioning on the whole disk (one ext4 partition plus swap), the default Xfce desktop and tool set (this includes nmap and hydra), and GRUB on the virtual disk (`/dev/sda`; the highlighted "Enter device manually" is the wrong choice). The network card stayed on `vmbr0` so the installer and updates had internet. Then, **on Kali**:
```bash
sudo apt update && sudo apt -y full-upgrade
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
sudo poweroff
```
   In Proxmox I set the CD/DVD drive to "Do not use any media" so the VM boots from its disk, then did step 17.
17. **Moved Kali onto the isolated bridge.** In Proxmox I changed Kali's network device from `vmbr0` to `vmbr1`. On Kali the interface is `eth0`, and NetworkManager's profile `Wired connection 1` was not active on it (problem 14). **On Kali:**
```bash
sudo nmcli con mod "Wired connection 1" ipv4.addresses 10.10.10.20/24 ipv4.method manual
sudo nmcli con up "Wired connection 1" ifname eth0
ip -br a        # eth0 shows 10.10.10.20/24
ip route        # only 10.10.10.0/24 dev eth0, no default route
```
   No gateway or DNS is set on purpose: Kali only talks to the honeypot.
18. **Isolation test, on Kali.** `ping -c 2 10.10.10.10` must work and a ping to a home-LAN address (the router) must **fail**. Result: the honeypot answered (0% loss), and the home-LAN ping failed with "Network is unreachable", meaning Kali has no route out at all.
19. **Snapshots (RAM off):** Kali `clean-isolated`, honeypot `pre-attack-tests`, both taken before the first test so I can roll back.
20. **Source address test.** Prediction: a login from Kali is logged with source `10.10.10.20`, not Docker's internal bridge address (`172.17.0.1`). If it showed the bridge address, every attacker would look like one machine and a per-address detection rule would not work. From Kali: `ssh root@10.10.10.10` with the rejected password `123456`. On the honeypot, copy the log out (step 11) and run:
```bash
jq -r 'select(.eventid=="cowrie.login.failed") | .src_ip' ~/cowrie.json | tail -n 1
```
   Result: `10.10.10.20`. Docker's published port keeps the real source address.
21. **Port scan, on Kali:**
```bash
nmap -n -sV -p- -T4 10.10.10.10
```
   `-p-` scans all 65,535 ports, `-sV` asks open ports which software they run, `-T4` speeds it up, and `-n` skips DNS lookups (without it nmap crashed, problem 15).
22. **Password guessing, on Kali.** Wordlist of seven made-up guesses: six that Cowrie's rules reject (`root`, `123456` and four containing `honeypot`), then one ordinary word that it accepts.
```bash
printf 'root\n123456\nhoneypot\nhoneypot1\nhoneypot2\nhoneypot3\n' > ~/pw.txt
echo 'any-other-word' >> ~/pw.txt
hydra -l root -P ~/pw.txt -t 4 ssh://10.10.10.10
```
   `-t 4` runs four guesses in parallel (more can make SSH servers drop connections). The rejected guesses come first because `hydra` stops at the first accepted password: with only accepted ones in the list, a single failure would be logged and a brute-force rule would never trigger.
23. **Fake-shell session, on Kali.** `ssh root@10.10.10.10` with a made-up password Cowrie accepts, then `whoami`, `uname -a`, `cat /etc/passwd`, `ls`, `pwd`, `exit` (plus one mistyped command, which was logged like the rest). Then I copied the log out again and read it with the queries in section 5.

### Week 2 (02-12-2026 to 10-12-2026): my own honeypot in Python

These are "low interaction" honeypots: they fake just enough of a service to record what an attacker tries. I wrote and tested them on my own computer first, then copied them to VM 101. The code is kept in a separate repository.

24. **Log format.** Both honeypots write one JSON object per line, copying Cowrie's field names: `timestamp` (UTC), `eventid` (`mypot.<thing>`), `session`, `src_ip`, `src_port`, `dst_port`, plus fields for the event. This lets one script read all the logs. A lock around the file write stops two threads mixing their lines.
25. **SSH honeypot (paramiko).** The server offers password login only and refuses every attempt, logging the username and password. It announces `SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13`, which matches the real VM. Its host key is generated once and saved, so clients don't see it change. A connection that never sends a client version string is typical of a scanner.
26. **HTTP honeypot (standard library).** `ThreadingHTTPServer` serves a fake router login page and answers every form submission with "Invalid credentials". It records the path, User-Agent, username and password. Everything the client sends is treated as hostile: `Content-Length` is checked and capped at 4096 bytes, bytes that aren't valid text are replaced, and input is never echoed into the page.
27. **Firewall.** Unlike Docker's published ports, these are ordinary processes, so ufw blocks them until allowed, on the trap card only:
```bash
sudo ufw allow in on ens19 to 10.10.10.10 port 2223 proto tcp
sudo ufw allow in on ens19 to 10.10.10.10 port 8080 proto tcp
```
28. **Run as services.** One systemd unit per honeypot so they start at boot (the HTTP unit differs only in script and port):
```ini
[Unit]
Description=Mini honeypot (SSH on 2223)
After=network.target

[Service]
User=<user>
WorkingDirectory=/home/<user>/minipot
ExecStart=/home/<user>/minipot/.venv/bin/python honeypot/ssh_pot.py 10.10.10.10 2223
Restart=on-failure
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```
   Checked with `sudo ss -tlnp` (both ports on `10.10.10.10` only) and a reboot (both came back). Snapshot `minipot-running`.
29. **Attacked both from Kali** with `nmap`, `ssh`, `curl`, `hydra` and `nc`, then compared them with Cowrie (table in section 5).

### Week 3 (11-12-2026 onwards): detection and reporting

30. **Log parser (11-12-2026).** A Python script reads every `cowrie.json*` file and `honeypot.json`, and counts events, connections and failed logins per source, top usernames and passwords, and commands per session. Failed logins from all three honeypots are matched by the ending `login.failed`. Broken lines are counted and skipped. I checked its numbers against `jq`.
31. **Detection rule (15-12-2026).** Alert when one address has **5 or more failed logins within 60 seconds**. Events are sorted by time first, each address has its own sliding window, one burst gives one alert, and attempts with an empty username are ignored (see problem 22).
32. **Chart and ATT&CK mapping (15-12-2026).** A second script draws failed logins per minute (alert minutes in red) and a table of the most tried credentials.
33. **Attack day (17-12-2026).** Took snapshot `pre-final-run`, started `tcpdump` on the trap card, then ran a script from Kali: full `nmap` scan, `hydra` against both SSH honeypots, and `curl` requests to the HTTP honeypot, with 70-second pauses so each burst is separate. A manual fake-shell session followed. Results are in section 5.

## 5. Verification

```bash
sudo ufw status verbose        # active, deny (incoming), 22222/tcp on ens18 ALLOW IN, IPv4 and IPv6
sudo ss -tlnp | grep -E ':22\b|:22222'   # 22222 owned by sshd/systemd; 10.10.10.10:22 owned by docker-proxy
ip -br a                       # ens18 has its home-LAN DHCP address, ens19 10.10.10.10/24
sudo docker ps                 # cowrie is Up, ports 10.10.10.10:22->2222/tcp
```

**Is port 22 really Cowrie, not the real SSH server?** Compare host keys. Different fingerprints mean different servers:
```bash
ssh-keyscan -p 22 10.10.10.10 2>/dev/null | ssh-keygen -lf -
ssh-keyscan -p 22222 10.10.10.10 2>/dev/null | ssh-keygen -lf -
```

**What the first log showed** (30 events, `src_ip` is `10.10.10.10` because I tested from the VM itself; from Kali it will be `10.10.10.20`):

| Events | Cause |
|---|---|
| five short connections, each: `session.connect`, `client.version`, `client.kex`, `session.closed`, with no login | my `ssh-keyscan` probing the port. This is what a scanner looks like in a honeypot log |
| `session.connect`, `client.version`, `client.kex`, `login.success` (user `root`), `client.size`, `client.var`, `session.params`, `command.input` (`exit`), `log.closed`, `session.closed` | one manual login and logout |

**After the rejected-login test** (26-11-2026), counting the event types with `jq -r '.eventid' ~/cowrie.json | sort | uniq -c`:

| Event | Count |
|---|---|
| `cowrie.session.connect` | 7 |
| `cowrie.session.closed` | 7 |
| `cowrie.client.version` | 7 |
| `cowrie.client.kex` | 7 |
| `cowrie.command.input` | 6 |
| `cowrie.login.success` | 2 |
| `cowrie.session.params` | 2 |
| `cowrie.client.size` | 2 |
| `cowrie.client.var` | 2 |
| `cowrie.log.closed` | 2 |
| `cowrie.login.failed` | 1 |

The one `cowrie.login.failed` is `root` with `123456`, as predicted. Each line is JSON with `eventid`, `session`, `protocol`, `src_ip`, `src_port`, `dst_ip`, `dst_port`, `timestamp` and `message`, plus `username` and `password` on login events. Things worth knowing:

- `timestamp` is in UTC (it ends in `Z`), so convert it to local time when making charts.
- The date in a rotated file's name is the UTC date too, which can be a day behind the date in Melbourne (UTC+11).
- `dst_ip` and `dst_port` show the container's own address and port (2222), not the trap address.
- For the tests from the VM itself, `src_ip` is `10.10.10.10`. Docker's port forwarding keeps the real source address for connections from Kali: those are logged as `10.10.10.20` (see below).

Inside the fake shell, the prompt showed the hostname `svr04`, `uname -a` reported a Debian 6.1 kernel, and `cat /etc/passwd` listed a stock set of users including one called `phil`. That is Cowrie's built-in fake system, not the real VM, which runs Ubuntu.

Cowrie's configured fake banner is `SSH-2.0-OpenSSH_9.2p1 Debian-2+deb12u3` (from its bundled config); `nmap -sV` from Kali reported the same version (see below).

**After the Kali tests (30-11-2026).** The passwords in this section are my own made-up test guesses.

| Check | Prediction | Result |
|---|---|---|
| `ping` the honeypot from Kali | replies | replies, 0% loss, under 1 ms |
| `ping` a home-LAN address (the router) from Kali | fails | "Network is unreachable": Kali has no route there at all |
| Source address of a rejected login from Kali | `10.10.10.20` | `10.10.10.20`, not Docker's bridge address |
| `nmap -n -sV -p- -T4 10.10.10.10` | only port 22 open | `22/tcp` open, reported as `OpenSSH 9.2p1 Debian 2+deb12u3`; the other 65,534 ports filtered, including the real SSH port; done in 88 seconds |
| `hydra` with 6 rejected guesses and 1 accepted | 5 to 6 failures, then one success | 6 `login.failed` within about 1 second, then one `login.success` |
| Fake-shell session | every command logged | 7 `command.input` events in one session |

What the log showed:

- **Failures from Kali:** 8 `login.failed` events in total, all with `src_ip` `10.10.10.20` (`jq -r 'select(.eventid=="cowrie.login.failed") | .src_ip' ~/cowrie.json | sort | uniq -c`): two from the manual test and six from `hydra`.
- **Connections versus attempts (01-12-2026):** across both log files there are 15 `session.connect` events, 8 from `10.10.10.20` (Kali) and 7 from `10.10.10.10` (tests run on the VM itself). One connection can carry several password attempts: `hydra` used 5 connections for its 7 tries. Count connections and login attempts separately.
- **`hydra` timing:** it runs four guesses at once, so the failures appear in a different order from the wordlist, and guesses already in flight still log their failures after the success is found. Six failures in about one second would trip a rule like "5 failed logins from one address within 60 seconds" (Week 3), while my two manual failures, 9 seconds apart, would not.
- **Fake shell:** every command was logged exactly as typed, including the mistyped one, which got `command not found`. `ls` in the fake home folder printed nothing.
- **Client fingerprints:** `cowrie.client.version` records the SSH client software (`jq -r 'select(.eventid=="cowrie.client.version") | .timestamp+" "+.session+" "+(.version // .message)' ~/cowrie.json`). The manual logins show `SSH-2.0-OpenSSH_10.6p2 Debian-1` (Kali's own `ssh`), and `hydra`'s five connections show `SSH-2.0-libssh_0.12.2`, all within 0.3 seconds. **nmap's connection has no `client.version` event at all.** I had predicted it would show its own client string, but with `-sV` it only reads the banner, so it appears as one connection with no version, key-exchange or login events. A tool signature plus a burst of connections is a possible detection idea for Week 3.
- **New event types** seen in this log: `cowrie.client.size`, `cowrie.client.var`, `cowrie.session.params` and `cowrie.log.closed` (already counted in the table above).
- **Evidence handling:** Cowrie stores typed passwords in plain text, so raw logs stay out of this repo.


### My honeypots compared with Cowrie (10-12-2026)

| Behaviour | Cowrie (22) | My SSH pot (2223) | My HTTP pot (8080) |
|---|---|---|---|
| Accepts any login? | Some (rules in step 10) | Never | Never |
| Records commands? | Yes | No shell | Not applicable |
| `nmap -sV` shows | `OpenSSH 9.2p1 Debian` | `OpenSSH 9.6p1 Ubuntu` | `Apache httpd 2.4.58` |
| What the scan leaves in the log | one connect | connect, then an error, no client version | a burst of GETs and a POST to `/sdk` |
| `hydra`, same 7 words | 6 failed, 1 success | 7 failed | not tested |
| `nc -z` (connect and close) | connect and close logged | connect and error logged | **nothing logged** |

### Detection rule results (logs up to 10-12-2026)

| Test | Result |
|---|---|
| The two `hydra` runs | one alert each |
| My two mistyped logins, 9 seconds apart | no alert |
| Made-up data: a user mistyping 3 times, then 3 more 30 s later | alert (**false positive**) |
| Made-up data: one guess every 20 s | no alert (**false negative**) |

Guesses spread over many source addresses would also get past it.

### MITRE ATT&CK mapping

| Observed | Technique |
|---|---|
| `nmap` scan | T1595 Active Scanning (T1046 Network Service Discovery if the scanner is already inside) |
| `hydra` password list | T1110.001 Brute Force: Password Guessing |
| Accepted login in Cowrie | T1078 Valid Accounts |
| Commands in the fake shell | T1059.004 Unix Shell |
| `whoami` | T1033 System Owner/User Discovery |
| `uname -a` | T1082 System Information Discovery |
| `cat /etc/passwd` | T1087.001 Account Discovery: Local Account |

### Attack day results (17-12-2026)

Run between 13:11 and 13:17 Melbourne time.

| Activity | What was recorded | Alert? |
|---|---|---|
| `nmap -n -sV -p- -T4` | all 65,535 ports probed, only 22, 2223 and 8080 answered | no (its `/sdk` POST has an empty username, so it is ignored) |
| `hydra` against Cowrie | 6 failures, then 1 success | yes, 13:14:03 |
| `hydra` against my SSH pot | 7 failures, no success | yes, 13:15:14 |
| Two `curl` form posts to my HTTP pot | 2 failures | no, under the threshold of 5 |
| Manual login to Cowrie | 1 success and 7 commands | no |

The rule raised exactly two new alerts, one per `hydra` run (four across all the logs). The 70-second pauses kept the two runs from merging into one burst.

The capture (131,744 packets) shows the scan as half-open connections (SYN, SYN-ACK, then reset), and the HTTP form posts with username and password readable in plain text.

![Failed logins per minute, alert minutes in red](screenshots/03-failed-logins-per-minute.png)

![The HTTP form post in Wireshark](screenshots/03-http-post-wireshark.png)

## 6. Lab vs production

- This is a home lab with no internet exposure. In production I'd use key-only logins, rate limiting and a management network separate from the honeypot.
- The admin address comes from DHCP. In production it would be a fixed reservation or a static address.
- The trap NIC and the admin NIC share one VM. In production the honeypot would sit on its own VLAN, with no path to management systems.
- Real internet exposure would bring real attackers, so it would need stricter isolation, monitoring and a legal check.
- Skilled attackers can recognise honeypots, for example by their behaviour or default settings. Cowrie's stock fake system (the hostname `svr04` and a user called `phil`) is one example. Changing it is a stretch goal.
- `nmap` also reported the network card's vendor, which identifies the machine as a Proxmox VM to anyone on the same network segment. The fake Debian banner and shell sit on a machine that really runs Ubuntu, which is another detail that would not hold up under close inspection.
- My HTTP honeypot can be spotted too: a malformed request gets Python's default error page, and neither that nor an empty connection is logged.
- A fixed threshold is easy to stay under. Production detection would add longer windows and count by target account as well as by source.
- My honeypot log has no rotation or size limit.

## 7. Problems met

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | Console blank for about 5 minutes after the install reboot | Unknown, cleared on its own or after a reset | Waited and reset |
| 2 | `ssh` refused on the address I'd noted | DHCP had given the VM a new address | Checked the current address with `ip -br a` on the VM console |
| 3 | Changing `Port` in sshd config did nothing | `ssh.socket` owns the port on Ubuntu 24.04 | Socket override (step 5) |
| 4 | SSH stopped listening completely | I masked `ssh.socket`, but the service depends on it | `systemctl unmask ssh.socket`, then the override |
| 5 | New port refused over IPv4 | Override listed only `22222`, which bound IPv6 only | List `0.0.0.0:22222` and `[::]:22222` separately |
| 6 | `ens18` showed no IPv4 right after `netplan apply` | DHCP lease takes a few seconds | Waited about 20 seconds |
| 7 | `ssh` timed out | Connected to port 22 without `-p 22222`; ufw drops it silently | Used `-p 22222` |
| 8 | `docker exec cowrie find ...` failed ("executable file not found") | The Cowrie image is stripped down: no `find` or `cat` inside | List files from outside with `sudo docker export cowrie \| tar -tf - \| grep <name>`, copy them with `docker cp` |
| 9 | `cowrie.json` missing from that file listing | `docker export` leaves out volumes, and the log folder is a volume | `sudo docker inspect -f '{{json .Mounts}}' cowrie` shows the volumes; `docker cp` can read from them. (The `GraphDriver` field is absent on this Docker version.) |
| 10 | `docker logs cowrie` showed no attacks | This Cowrie records events only in `cowrie.json` (`jsonlog` on, `textlog` off) | Read the JSON file with `jq` (step 11) |
| 11 | `ssh root@10.10.10.10` from the VM reached the real SSH server on 22222, not Cowrie: wrong banner, root refused, nothing logged | `/etc/ssh/ssh_config.d/10-port.conf` is a **client** config (`ssh_config.d`; the server's folder is `sshd_config.d`), so every `ssh` run on the VM defaults to port 22222 | Found with `ssh -v` ("Reading configuration data", "Connecting to ... port"). Use `ssh -p 22` for Cowrie tests from the VM. The file is still there and should be moved aside |
| 12 | I removed the container although its output was correct | Misread a correct result as a problem | Read the output first. `docker rm` also leaves a container's anonymous volumes behind, so an orphan volume with an old empty log remains; list with `sudo docker volume ls` |
| 13 | Kali VM would not boot the installer: "Boot failed: Could not read from CDROM (code 0009)", then it tried a network boot | I had downloaded the `arm64` Kali installer. The Proxmox host is an Intel machine, so it can't boot an ARM image. The download page can suggest the ARM build when browsing from an Apple Silicon Mac. The boot menu showed the disc as "Kali Linux arm64" | Removed that ISO and downloaded the `amd64` installer (the filename contains `amd64`), then selected it under VM 102, Hardware, CD/DVD Drive. Stop and start the VM afterwards so it picks up the change. Check the architecture in the filename before downloading |
| 14 | Kali: `ssh: connect to host 10.10.10.10 port 22: Network is unreachable` after moving the card to `vmbr1` | Kali had no address or route for the trap network: `eth0` was up with no IP, and NetworkManager's profile was not active on it (there is no DHCP server on `vmbr1`). "Unreachable" is a local routing error; a firewall drop would give "timed out" | Set the static address, then `sudo nmcli con up "Wired connection 1" ifname eth0` (step 17) |
| 15 | `nmap` crashed: ``Assertion `new_reqs.empty()' failed`` then `zsh: abort` | nmap tried reverse DNS lookups and the isolated network has no DNS server | Added `-n` (no DNS resolution) |
| 16 | `docker cp` said "Could not find the file" | I typed a shortened path inside the container | Use the full path from step 11, `/cowrie/cowrie-git/var/log/cowrie/cowrie.json` |
| 17 | `jq` printed "unexpected end of file" | A closing `]` was lost when typing the command into the Proxmox console | Use expressions without brackets (join fields with `+`), and check a failing command for missing characters first |
| 18 | A `jq` count on `cowrie.json` showed nothing from my 25 and 26 Nov tests: the earliest event was 30-11-2026 | Cowrie starts a new `cowrie.json` every day at midnight UTC and renames the old one `cowrie.json.YYYY-MM-DD`. My `docker cp` copied only the current file; the earlier tests were in `cowrie.json.2026-11-25` | Listed the log folder on the host (`sudo sh -c 'ls -l /var/lib/docker/volumes/*/_data/log/cowrie/'`), then copied the whole folder and read `cowrie.json*` (step 11) |
| 19 | `scp` from my Mac to the VM: `connect to host ... port 22222: Operation timed out` | The Mac was not on the home network (`ipconfig getifaddr en0` gave a public address, not a home-LAN one), so the VM's home-LAN address was out of reach. A timeout means packets are dropped, not that the VM is down | Did the `jq` work on the VM and left the copy to my Mac for when I'm home |
| 20 | Early drafts of my scripts failed silently: a wrong field name (`event_type` for `eventid`), `init__` for `__init__`, accepting logins without logging them, and a script with no `main()` call that exited without output | Python raised no error in any of these cases | Ran every script and checked the output and log, not just that it started |
| 21 | The HTTP pot broke on a non-numeric or negative `Content-Length` and on bytes that aren't valid UTF-8 | It trusted values the client controls | Validate and cap the length, decode with replacement, set a socket timeout |
| 22 | A plain `nmap -sV` counted as a failed login | An nmap script sends a POST to `/sdk`, and the pot logs every POST as a login attempt | The detection rule ignores attempts with an empty username |
| 23 | My honeypots needed firewall rules although Cowrie had not | Docker's published ports bypass ufw; ordinary processes don't | Allow ports 2223 and 8080 on the trap card only (step 27) |
| 24 | Pasting into the Proxmox console didn't work, and a `sudo` password prompt swallowed a pasted line | The web console has no paste; `sudo` reads the next line as the password | Use SSH for longer commands and run `sudo -v` first |

### What I learned

I learned the fundamentals of how honeypots work, both by running an existing one (Cowrie) and by building a very basic one of my own from scratch.

I also got practice reading and filtering traffic in Wireshark, which I hadn't really used since first year of university.

I found the whole process intriguing, and it made me realise how much I still have to learn.

## 8. Where this project stands and what's next

**Done**
- [x] Isolated bridge `vmbr1`, DC01 snapshot `pre-honeypot-lab`
- [x] Honeypot VM 101, hardened, real SSH on 22222, trap NIC on `vmbr1`, snapshot `clean-base`
- [x] Cowrie running on `10.10.10.10:22`, writing `cowrie.json`, snapshot `cowrie-running`
- [x] First login captured and read with `jq`
- [x] Rejected login and fake-shell commands tested, log fields confirmed (26-11-2026)
- [x] Kali VM 102 installed and moved onto `vmbr1` only (10.10.10.20), snapshot `clean-isolated` (30-11-2026)
- [x] Isolation proved (home-LAN ping fails, honeypot ping works), snapshot `pre-attack-tests`
- [x] Source address check, `nmap` scan, `hydra` run and fake-shell session done and read back from the log (30-11-2026)
- [x] Failed logins, commands and connections counted with `jq` across all log files; log folder copied to `~/cowrie-logs` on the VM (01-12-2026)
- [x] Log folder copied to my own computer (01-12-2026)
- [x] Week 2: SSH and HTTP honeypots built, deployed as services and compared with Cowrie (10-12-2026)
- [x] Week 3: parser, detection rule, chart and ATT&CK mapping (15-12-2026)
- [x] Attack day with packet capture (17-12-2026)

**Next (in order)**
1. Optional tidy: apply pending updates and restart the VM, move `/etc/ssh/ssh_config.d/10-port.conf` aside, remove the leftover Docker volume.
2. Possible stretch goals: a fake shell for my SSH pot, log empty HTTP connections, edit Cowrie's fake system.

## 9. Safety rules for this lab

- The honeypot and Kali stay on the isolated bridge `vmbr1`. No router port forwarding, no tunnels, no exposing it to the internet.
- Only attack `10.10.10.10` from Kali.
- Never type a real password into the honeypot. Cowrie records passwords in plain text. Use made-up ones.
- This repo is public: no admin addresses, login details, keys, real credentials or unredacted logs here.

## 10. Rollback

- Revert VM 101 to `cowrie-running` (Cowrie working) or `clean-base` (hardened, no Cowrie), or delete the VM.
- Rolling back VM 101 also reverts the Docker log volume, so copy the whole log folder (`cowrie.json` and the dated `cowrie.json.*` files) off the VM first.
- Remove my honeypots: `sudo systemctl disable --now minipot-ssh minipot-http`, delete their unit files, and delete the two ufw rules.
- Remove Cowrie only: `sudo docker rm -f cowrie`. Copy the log out first. Add `-v` to also delete its volumes (this deletes the logs).
- Remove the isolated bridge: delete `vmbr1` under System -> Network and apply the configuration.

## 11. Glossary

| Term | Meaning |
|---|---|
| Bridge (`vmbr0`, `vmbr1`) | A virtual network switch inside Proxmox. `vmbr1` has no physical port, so it is cut off from everything else |
| NIC | Network interface card; here a virtual one |
| Trap NIC / admin NIC | The VM's card on the isolated bridge (where attackers connect) and its card on the home LAN (how I manage it) |
| Snapshot | A saved state of a VM that I can return to |
| Docker volume | Storage that lives outside a container's own filesystem. Cowrie's logs are in one |
| `jq` | A command-line tool for reading JSON |
| `nmap` | A port scanner: it finds which network ports a machine answers on. `-sV` also asks each open port which software it runs, and `-n` skips DNS lookups |
| `hydra` | A password-guessing tool for logins such as SSH. Used here only against my own honeypot |
| Banner | The text a server announces when you connect: for SSH, its software name and version. Cowrie announces a Debian OpenSSH version |
| Honeypot / honeynet / honeytoken | A decoy system / a network of decoys / a decoy credential or file that should never be used |

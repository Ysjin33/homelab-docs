# Runbook: Reach the lab from outside home

## When to use
I'm away from my home network and need the Proxmox web UI or a shell on DC01.

## Before I start
- The host and the device I'm using are both signed in to my private VPN.
- Key expiry is disabled on the host, so it won't drop off while I'm away.

## Steps
1. Turn on the VPN on my device.
2. Open the host's VPN address (kept in my private notes) on port 8006.
3. Accept the certificate warning and log in.
4. For DC01, connect over SSH to its address in the [IP table](../README.md) (account details in my private notes), then type `powershell`.

## Verify
The Proxmox web UI loads with Wi-Fi off. I tested this from my phone on mobile data on 18-12-2026.

SSH to DC01 worked from my laptop on 18-12-2026, with the traffic going through the VPN tunnel while on home Wi-Fi. I haven't tried SSH from another network yet.

## Notes
- The host advertises my home LAN to the VPN, so I can reach VMs on it. The isolated honeypot network is not advertised.
- IP forwarding has to be on for both IPv4 and IPv6. With only IPv4 on, the VPN health check reported forwarding as disabled after a reboot.
- In production I'd use a trusted certificate, a named admin account with MFA, and review any device that has key expiry disabled.

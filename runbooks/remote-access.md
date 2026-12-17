# Runbook: Reach the lab from outside home

## When to use
I'm away from my home network and need the Proxmox web UI.

## Before I start
- The host and the device I'm using are both signed in to my private VPN.
- Key expiry is disabled on the host, so it won't drop off while I'm away.

## Steps
1. Turn on the VPN on my device.
2. Open the host's VPN address (kept in my private notes) on port 8006.
3. Accept the certificate warning and log in.

## Verify
The Proxmox web UI loads with Wi-Fi off. I tested this from my phone on mobile data on 18-12-2026.

## Notes
- Only the Proxmox host is set up for direct access. I haven't advertised a route to the VMs.
- In production I'd use a trusted certificate, a named admin account with MFA, and review any device that has key expiry disabled.

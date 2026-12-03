---
title: 'Fix IONOS VPS Network Connectivity After the December 2026 Outage'
date: '2026-12-03'
description: 'IONOS VPS still unreachable after the December 2026 outage? Restore network connectivity on Ubuntu by restarting systemd-networkd without rebooting your server.'
author: emma
---

If your IONOS VPS is still unreachable following the December 2026 infrastructure outage, your networking service may be stuck in a failed state, even after the underlying network has been restored.

After days of downtime, I restored connectivity to my Ubuntu VPS with a single command.

## The Fix

Open the remote console through the IONOS Cloud Panel, log in, and run:

```bash
sudo systemctl restart systemd-networkd
```

Verify that connectivity has been restored:

```bash
ip -4 a
ip route
ping -c 3 1.1.1.1
```

My server immediately regained its public IPv4 address, default gateway, and internet connectivity. SSH and hosted applications became accessible again.

## Symptoms

- VPS marked as running but completely unreachable.
- Remote console still accessible.
- Network interface up but missing its IPv4 address.
- Empty routing table.
- DNS resolution failures.
- `ping: connect: Network is unreachable`

Running `networkctl status ens6` showed:

```text
State: degraded (failed)
```

## Why This Works

It appears that systemd-networkd entered a failed state during the infrastructure outage and did not automatically recover once networking became available again.

Manually renewing the DHCP lease did not resolve the issue, but restarting the networking service did.

This fix applies to servers using systemd-networkd and does not require rebooting the VPS. It will not resolve an ongoing provider-side network outage.

Hopefully, this saves someone else hours of troubleshooting. Remember to back up your data once connectivity is restored.

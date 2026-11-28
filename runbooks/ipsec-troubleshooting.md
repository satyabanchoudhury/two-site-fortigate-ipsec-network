# Runbook · Site-to-Site IPsec / SD-WAN Troubleshooting (FortiGate)

Use this when users at one site cannot reach resources at the other, or when monitoring reports a tunnel / SLA failure.

## 1. Check overall status

```
get vpn ipsec tunnel summary
diagnose sys sdwan health-check status HC-SITE2
diagnose sys sdwan service4
```

- Which tunnels are `up`? Which are out of SLA?
- Is traffic currently using the expected member (T1 normally)?

## 2. Check the underlying ISP link

```
get system interface physical wan1
execute ping-options source <wan1-ip>
execute ping 8.8.8.8
diagnose sys link-monitor status
```

If the ISP link is down, raise a ticket with the ISP. SD-WAN should already have moved traffic to T2/T3, so confirm users are working and record the incident.

## 3. Debug IKE negotiation (phase 1 / phase 2)

```
diagnose vpn ike log filter rem-addr4 203.0.113.50
diagnose debug application ike -1
diagnose debug enable
# reproduce / wait for negotiation, then:
diagnose debug disable
diagnose debug reset
```

| Symptom in debug | Likely cause | Fix |
|---|---|---|
| `no proposal chosen` | Encryption / DH mismatch | Align phase1/phase2 proposals and DH groups on both sides |
| `authentication failed` / `PSK mismatch` | Wrong pre-shared key | Re-enter the PSK on both firewalls |
| `peer SA proposal not match local policy` | Phase 2 selectors differ | Make src/dst subnets mirror each other |
| No response from peer | UDP 500/4500 blocked, wrong remote-gw, ISP CGNAT | Verify remote public IP and that IKE/NAT-T are reachable |

## 4. Tunnel is up but traffic fails

```
diagnose vpn tunnel list name S1-S2-T1
get router info routing-table details 10.20.10.10
diagnose sniffer packet any 'host 10.20.10.10 and icmp' 4 0 l
diagnose debug flow filter addr 10.20.10.10
diagnose debug flow trace start 20
diagnose debug enable
```

Check, in order:

1. **Route:** does `10.20.0.0/16` point to the SD-WAN zone and not the blackhole route?
2. **Policy:** is there an accept policy `internal → VPN-OVERLAY` with the right addresses? The flow trace shows `Denied by forward policy check` if not.
3. **Remote side:** run the same checks on FW-SITE2 (return route and policy).
4. **Host firewall:** check Windows Firewall or the server ACL on the target host.

## 5. Flapping tunnel

- Review `diagnose sys sdwan health-check status`: loss/latency spikes point to ISP quality issues.
- Check the DPD and rekey settings match on both sides.
- Consider raising `failtime` or the SLA thresholds if a jittery but usable link keeps flapping.

## 6. Close out

- Confirm all three tunnels are `up` and within SLA.
- Document the root cause, timeline and fix in the incident ticket.
- If configuration changed, back up both firewalls (`execute backup config`) and update the network documentation.

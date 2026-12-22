# Setup incident: both VMs lost external TCP connectivity

[Lab overview](../README.md) · [Network topology](network-topology.md)

**Actual lab issue · Retrospective · Connectivity restored with a runtime change**

Ubuntu stalled during `sudo apt update`. The first error I noticed was an unreachable IPv6 address. Examining the full output then also showed me that connections to IPv4 addresses were timing out too. Forcing IPv4 alone would not explain or address those failures.

## Narrowing the scope

| Test | Observed result |
|---|---|
| Ubuntu → 91.189.91.82, TCP 80 and 443 | Failed on both ports |
| Windows and Ubuntu → 1.1.1.1, TCP 443 | Failed on both guests |
| CachyOS Host → 91.189.91.82, TCP 80 | Succeeded |
| Libvirt network definition | NAT enabled, two connections, bridge virbr2 |
| Global IPv4 forwarding | Enabled |

The host could reach the same repository endpoint that Ubuntu could not. Windows also failed an external TCP test. That made the shared host network a better place to investigate than Ubuntu's package configuration.

## Following the packet

On CachyOS I captured a connection attempt:

```bash
sudo tcpdump -nni any 'host 91.189.91.82 and tcp port 80'
```

Two observations of the same SYN, shortened from the capture:

```text
19:43:14.007213 vnet0 P   IP 192.168.150.116.34976 > 91.189.91.82.80: Flags [S]
19:43:14.007213 virbr2 In IP 192.168.150.116.34976 > 91.189.91.82.80: Flags [S]
```

The SYN was repeatedly visible at the virtual interface and bridge, but the capture showed no matching outbound packet on wlan0. The NAT chain had a matching masquerade rule. Its presence did not mean traffic was reaching it.

## Decisive check

```console
$ ip -4 route get 91.189.91.82 from 192.168.150.116 iif virbr2
RTNETLINK answers: No route to host
```

| Kernel setting | Recorded value |
|---|---|
| net.ipv4.ip_forward | 1 |
| net.ipv4.conf.virbr2.forwarding | 0 |
| net.ipv4.conf.wlan0.forwarding | 0 |
| net.ipv4.conf.default.forwarding | 0 |

## Resolution and limits

I enabled IPv4 forwarding on the two interfaces used by this lab:

```bash
sudo sysctl -w net.ipv4.conf.virbr2.forwarding=1
sudo sysctl -w net.ipv4.conf.wlan0.forwarding=1
```

Connectivity returned after the changes. Because both settings changed together, the test did not isolate their individual effects. The runtime settings may reset after reboot or interface recreation.

**Lesson:** Check the path a guest packet actually takes. A successful request from the host and a global forwarding value of 1 were insufficient to establish that guest traffic could leave the bridge.

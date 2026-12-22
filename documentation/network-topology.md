# Network topology

[Lab overview](../README.md) · [Working baseline](baseline-configuration.md)

```mermaid
flowchart TD
    Internet --- Router["Home router"]
    Router --- Wifi["CachyOS · wlan0"]
    Wifi --- NAT["IPv4 forwarding and NAT"]
    NAT --- Bridge["support-lab · virbr2 · 192.168.150.1/24"]
    Bridge --- Win["WIN-CLIENT01 · Windows 11 Pro"]
    Bridge --- Linux["linux-client01 · Ubuntu Server · enp1s0"]
```

## Address plan

| Address | Role |
|---|---|
| 192.168.150.0/24 | Lab subnet, mask 255.255.255.0 |
| 192.168.150.1 | Host bridge address and guest gateway; DNS forwarder in the exercises |
| 192.168.150.100–200 | DHCP pool, 101 possible leases |
| 192.168.150.116 | Ubuntu address observed during setup, not a reservation |
| 192.168.150.254 | Intentionally unused address for fault simulation |
| 192.168.150.255 | Broadcast address |

## Two paths through the lab

**Windows to Ubuntu:** The two guests share a subnet. Windows can send traffic directly through the virtual bridge to Ubuntu. Opening the test page on port 8080 does not require the home router or internet access.

**Ubuntu to a package mirror:** Ubuntu sends off subnet traffic to 192.168.150.1. CachyOS forwards it through the Wi-Fi interface, translating the source address with NAT. Replies must also travel back through the host. This distinction mattered during the [setup incident](host-forwarding.md).

The lab uses its own libvirt network rather than the Active Directory lab's isolated LAN. NAT allows outbound internet access without completely isolating the lab from the home network.

## Inspect the network from CachyOS

```bash
virsh -c qemu:///system net-dumpxml support-lab
virsh -c qemu:///system net-dhcp-leases support-lab
```

The first command shows the network definition. The second shows DHCP leases, not every possible static address. Confirm the current guest IP inside each VM before testing.

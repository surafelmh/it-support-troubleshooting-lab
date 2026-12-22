# Known-good network checks

[Lab overview](../README.md) · [Topology](network-topology.md)

These are the checks used to distinguish a healthy setup from a simulated failure. The expected values below are not raw terminal output. Both guests normally use DHCP; their exact addresses can change.

| Machine | Configuration | Normal behavior |
|---|---|---|
| WIN-CLIENT01 | Windows 11 Pro, 4 vCPUs, automatic IPv4 and DNS | Adapter up, lab address, default route via 192.168.150.1 |
| linux-client01 | Ubuntu Server, enp1s0, DHCP | Interface up, lab address and default route via 192.168.150.1 |
| CachyOS | QEMU/KVM, libvirt, virt-manager | support-lab active; forwarding works between virbr2 and wlan0 |

## Windows PowerShell

```powershell
Get-NetAdapter
ipconfig /all
route print -4
ping 192.168.150.1
ping 1.1.1.1
nslookup example.com
Test-NetConnection example.com -Port 443
```

Check the active adapter, not a disconnected one. The default route is the row with destination and mask both set to 0.0.0.0. Record the DNS server separately: a valid gateway does not guarantee a working resolver.

## Ubuntu console

```bash
ip -br addr
ip -4 route
resolvectl status enp1s0
ping -c 3 192.168.150.1
ping -c 3 1.1.1.1
resolvectl query example.com
curl -4 -I https://example.com
```

Compare the address with the DHCP pool and save the full default route, including any metric. The DNS server shown for enp1s0 is more useful than a local stub address in /etc/resolv.conf.

## How to interpret the checks

- A local gateway reply tests the path to the bridge. It does not prove that the host forwards traffic.
- A successful external ping tests ICMP, not TCP or DNS. A failed ping alone is inconclusive.
- A DNS answer confirms name resolution. An HTTP response from curl also tests the connection to the site.
- For peer testing, ping Ubuntu's current IPv4 address from Windows. Test TCP 8080 only while the lab web server is running.

## Reset between exercises

Use the VM console rather than SSH when changing connectivity. Restore automatic Windows IP and DNS settings, check the Ubuntu route and resolver, and repeat the original failed test. If both guests lose external access after restarting the host, check [host forwarding](host-forwarding.md) before changing guest settings.

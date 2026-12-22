# IT Support & Network Troubleshooting Lab

**Surafel Muluneh** · Windows 11 Pro · Ubuntu Server · Jira Service Management · QEMU/KVM

I built this two-VM lab to practice taking a support request from the first user report through diagnosis, repair and verification.

## Real Troubleshooting that Occured

During setup, Ubuntu Server could not download packages and Windows failed an external TCP test. My CachyOS host could reach the same Ubuntu endpoint. I used a packet capture and a routing lookup to narrow the problem to host forwarding.

**[Read the investigation, including the packet trace and fix](documentation/host-forwarding.md)**

## Eight simulated Jira incidents

I played the roles of the employee requesting help and the technician responding in a Jira environment. The reports preserve the original summaries, descriptions, internal notes and public comments in chronological order. The table adds a short diagnosis for each. IT-4 and IT-6 cover the same Linux adapter fault in separate requests. IT-5 was not in the resolved list.

| Ticket | Platform | Reported symptom | Lab fault |
|---|---|---|---|
| [IT-1](tickets/IT-1-windows-dns.md) | Windows | Workstation unable to access websites | Incorrect DNS server |
| [IT-2](tickets/IT-2-windows-gateway.md) | Windows | Internet not working | Incorrect default gateway |
| [IT-3](tickets/IT-3-windows-dhcp.md) | Windows | Workstation is not connected to internet | Missing DHCP lease |
| [IT-4](tickets/IT-4-linux-interface.md) | Ubuntu | Workstation can't communicate with local devices | Disabled network interface |
| [IT-6](tickets/IT-6-linux-interface.md) | Ubuntu | My Linux computer lost its network connection | Disabled network interface |
| [IT-7](tickets/IT-7-linux-route.md) | Ubuntu | Unable to connect to internet | Missing IPv4 default route |
| [IT-8](tickets/IT-8-linux-dns.md) | Ubuntu | Unable to access websites on Linux computer | Incorrect DNS resolver |
| [IT-9](tickets/IT-9-web-service.md) | Windows + Ubuntu | Unable to access the company website | Stopped HTTP service on TCP 8080 |

## Lab design

[Network diagram and address plan](documentation/network-topology.md) · [Baseline checks](documentation/baseline-configuration.md)

I used a dedicated virtual network so I could change one guest setting at a time without modifying my Active Directory lab. For each exercise, the customer reports a symptom through the portal. The technician uses the Jira queue to investigate, records technical findings in an internal note, then replies after retesting the original problem.


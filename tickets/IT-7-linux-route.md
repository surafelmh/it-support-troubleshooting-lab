# IT-7 · Unable to connect to internet

[All tickets](../README.md) · [Evidence guide](../screenshots/IT-7/README.md)

**Status:** Resolved · **Resolution:** Fixed · **Priority:** Medium

## Description

> I can access internal company resources, but I can’t access anything outside of the company network. Any help?  

## Internal note

> Ran ip -br addr to confirm that enp1s0 had a valid IPv4 address  
>
> Successfully pinged the default gateway, meaning local network connectivity is successful  
>
> Attempt to ping 1.1.1.1 failed  
>
> Inspected routing table using ip route and identified a missing default route  
>
> Restored the default route using sudo ip route add default via 192.168.150.1 dev enp1s0  
>
> Verified the restored route by checking the routing table with ip route again  
>
> External IP connectivity tests were successful  

## Reply to customer

> Hi,  
> Your workstation was missing a network configuration setting required to communicate with external networks. I’ve restored the correct configuration and external network access has returned.  
> Thank you,  
> Surafel  

# IT-6 · My Linux computer lost its network connection

[All tickets](../README.md) · [Evidence guide](../screenshots/IT-6/README.md)

**Status:** Resolved · **Resolution:** Fixed · **Priority:** Medium

## Description

> My computer suddenly lost its network connection. I can’t access websites or other network resources. Could someone please take a look?  

## Internal note

> Ran ip -br link and ip -br addr to view the network interface status and IP configuration  
>
> Identified that the enp1s0 network interface was disabled  
>
> Ran ip route to inspect routing table and confirmed the workstation could not reach its default gateway  
>
> Re-enabled the network interface using sudo ip link set enp1s0 up  
>
> Verified that the interface obtained valid IP configuration through DHCP  
>
> Testing gateway connectivity and DNS resolution was successful  

## Reply to customer

> Hi,  
> Your workstation’s network adapter was disabled, which was preventing you from connecting to the network. I’ve re-enabled the adapter and verified that normal connectivity has been restored.  
> Thank you,  
> Surafel  

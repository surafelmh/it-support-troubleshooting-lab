# IT-4 · Workstation can't communicate with local devices

[All tickets](../README.md) · [Evidence guide](../screenshots/IT-4/README.md)

**Status:** Resolved · **Resolution:** Fixed · **Priority:** Medium

## Description

> Computer can not access local network resources after a network configuration change  

## Internal note

> Ran ip -br link and ip -br addr to inspect the network interface status and IP configuration  
>
> Confirmed that the workstation could not communicate with the default gateway  
>
> Re-enabled the network interface with sudo ip link set enp1s0 up  
>
> Verified that the interface obtained correct network configuration through DHCP  
>
> Confirmed gateway connectivity, DNS resolution, and internet access.  

## Reply to customer

> Hi,  
> Your workstation’s network adapter was disabled, which prevented it from connecting to the network. I’ve re-enabled the adapter and verified that normal connectivity has been restored.  
> Thank you,  
> Surafel  

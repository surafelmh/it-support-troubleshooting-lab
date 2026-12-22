# IT-3 · Workstation is not connected to internet

[All tickets](../README.md) · [Evidence guide](../screenshots/IT-3/README.md)

**Status:** Resolved · **Resolution:** Fixed · **Priority:** Medium

## Description

> Workstation has suddenly lost access to internet connection  

## Internal note

> Ran Get-NetAdapter and confirmed the Ethernet adapter was enabled  
>
> Used ipconfig /all and identified the workstation lacked a valid IPv4 configuration  
>
> Attempted to ping the default gateway, which failed  
>
> Identified a missing DHCP lease as the cause of the connectivity issue  
>
> Ran ipconfig /renew to obtain a new DHCP lease  
>
> Verified valid IP addressing, gateway connectivity, DNS resolution, and internet access.  

## Reply to customer

> Hi,  
> Your workstation had lost its assigned network address, which prevented it from connecting to network resources. I’ve renewed its network configuration and verified that connectivity has been restored.  
> Thank you,  
> Surafel  

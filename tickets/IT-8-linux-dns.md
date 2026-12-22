# IT-8 · Unable to access websites on Linux computer

[All tickets](../README.md) · [Evidence guide](../screenshots/IT-8/README.md)

**Status:** Resolved · **Resolution:** Fixed · **Priority:** Medium

## Description

> The computer says it is connected to the internet, but I can’t access websites.  

## Internal note

> Ran ip -br addr and ip route to verify valid IP addressing and routing configuration  
>
> Successfully pinged the default gateway and external IP address, indicating network connectivity  
>
> Ran resolvectl status and identified an incorrect DNS server address (192.168.150.254)  
>
> Attempted domain name resolution using resolvectl query example.com, but this failed  
>
> Successfully queried the correct DNS server using dig, indicating a DNS client configuration issue  
>
> Restired the original DNS configuration using sudo resolvectl revert enp1s0  
>
> Verified successful DNS resolution and HTTPs connectivity  

## Reply to customer

> Hi,  
> An incorrect network setting was preventing your workstation from accessing websites by their names. I’ve corrected the configuration and verified that online resources are accessible again.  
> Thank you,  
> Surafel  

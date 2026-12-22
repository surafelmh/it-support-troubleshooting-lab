# IT-2 · Internet not working

[All tickets](../README.md) · [Evidence guide](../screenshots/IT-2/README.md)

**Status:** Resolved · **Resolution:** Fixed · **Priority:** Medium

## Description

> My computer is connected to the network, and I can still access some internal company resources, but I can't open any internet websites. Could someone please take a look?  

## Internal note

> Ran ipconfig /all to review IPv4  
>
> Ran route print to view the routing table  
>
> Successfully pinged local Ubuntu Server workstation  
>
> Ping 1.1.1.1 failed  
>
> Identified incorrect default gateway of 192.168.150.254  
>
> Resolution: Corrected default gateway to 192.168.150.1 and restored automatic IP and DNS assignment through DHCP  

## Reply to customer

> Hi, I’ve identified and corrected an incorrect network setting that was preventing your computer from accessing the internet. I’ve tested the connection and confirmed that internet access has been restored.  
> Thank You,  
> Surafel  

# IT-1 · Workstation unable to access websites

[All tickets](../README.md) · [Evidence guide](../screenshots/IT-1/README.md)

**Status:** Resolved · **Resolution:** Fixed · **Priority:** Medium

## Description

> The affected device is WIN-CLIENT01. The user does not have any internet connection.  

## Reply to customer

> Hi, thank you for reporting this issue. Are you experiencing this issue with all websites or only specific ones? also, when did you first notice the problem.  
> Thank You,  
> Surafel  

## Customer follow-up

> It is affecting all websites. I first noticed the issue today, and restarting didn’t help.  

## Internal note

> Ran ipconfig /all and confirmed valid IPv4 addressing, subnet mask, and default gateway.  
>
> Successfully pinged the default gateway  
>
> successfully pinged 1.1.1.1  
>
> Ran nslookup example.com, which resulted in a DNS request timeout.  
>
> Root Cause: The workstation was manually configured to use an unreachable DNS server (192.168.150.254)  
>
> Next Action: Restore automatic DNS assignment, clear the DNS resolver cache, and verify internet connection  

## Internal note

> Resolution: Restored automatic DNS server assignment on WIN-CLIENT01 and cleared DNS resolver cache using ipconfig /flushdns  

## Reply to customer

> Hi,  
> the issue was caused by an incorrect network configuration on you workstation. I’ve corrected your settings and verified that website access has been restored. Please let me know if you have any more issues  
> Thank you,  
> Surafel  

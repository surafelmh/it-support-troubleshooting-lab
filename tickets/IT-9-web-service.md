# IT-9 · Unable to access the company website

[All tickets](../README.md) · [Evidence guide](../screenshots/IT-9/README.md)

**Status:** Resolved · **Resolution:** Fixed · **Priority:** Medium

## Description

> I can’t access the internal company website. Other websites work fine, it’s only the company website  

## Internal note

> Successfully pinged the Ubuntu server from WIN-CLIENT01  
>
> Ran Test-NetConnection against TCP port 8080, which returned an unsuccessful result.  
>
> Inspected listening TCP sockets on the Ubuntu server using sudo ss -lntp  
>
> Identified that the HTTP service was no longer running and no process was listening on port 8080  
>
> Restart the Python HTTP server on the Ubuntu machine  
>
> Retested TCP port 8080 from Windows and connection was successful  
>
> The internal company website is once again accessible  

## Reply to customer

> Hi, The internal website was unavailable because its associated web service had stopped running. I’ve restarted the service, and the website is once again accessible.  
> Thank you,  
> Surafel  

**A brief (one sentence) summary describing what you did in the lab.**
> Observing how ARP packages operate when pinging neighbors or out of network IP's

**Any commands or instructions that you found useful and will need to use again in the future.**
>ip -s -s neigh flush all was useful for clearing our cache and will probably be used in the future 

**Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.**
> wireshark was not capturing any packets for a bit but after a reset it worked fine.

**Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well.**
> the neigh flush all dumped our cache on linux, we actually had to operate on linux for this lab as the windows VMS's were down at the time. It's nice that it actually tells us what IP's were flushed out
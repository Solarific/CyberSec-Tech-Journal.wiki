**A brief (one sentence) summary describing what you did in the lab.<br />**
> This lab gave us an overview on the uses and methods of RIPV2 routing in a simple demenstration

**Any commands or instructions that you found useful and will need to use again in the future.<br />**
> The use of CNTRL-C to navigate the config terminal on routers, alongside show ip route showing all connections from said routers

**Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.<br />**
> I had no notable problems in terms of commands, everything ran pretty smoothly since it was decently simple. I will say i initially mis read the RIP PDU table but after a bit of staring i managed t understand it. Every bit in RIP section was marked as 0x0000 ect, but looking below that section displayed the actual packets i should be looking for, which gave me a better understanding of RIPV2. Shoutout simulation mode
**Lab report**


>![{A62FBAE0-5702-4D4B-87CF-9BD2B2D6E247}](https://github.com/user-attachments/assets/1fff3208-a3e7-4a46-aed8-b8906f2c6fbf)

> configuring RIPv2 on Cisco <br />
> Here is the configuration for R2 in our example:<br />
>>From "config" mode type:<br /> <br />
>>>router rip<br /><br />
>>This will now put you in "router config mode"<br /> <br />
>>Then specify the version with<br /> <br />
>>>version 2<br /> <br />
>>And then specify the networks directly connected to Router 2<br /> <br />
>>>network 192.168.30.0<br /> <br />
>>>network 10.10.20.0<br /> <br />





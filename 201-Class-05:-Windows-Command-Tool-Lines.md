As an IT professional in the help desk, you need to be able to quickly identify areas of vulnerabilities.  To use tools that prevent and better assist in protecting the network. 

Port 139 is used by SMB dialects that communicate over NetBIOS. It operates as an application layer network protocol for device communication in Windows operating systems over a network. For example, printers and serials ports communicate via Port 139.
Here are some other ways you can keep ports 139 and 445 secure from hackers.
Reference: https://www.upguard.com/blog/smb-port 

Avoid Exposing SMB Ports
‍Ports 135-139 and 445 are not safe to publicly expose and have not been for a decade.

Patch Everything
‍Keep your systems up-to-date to avoid exploits of known [vulnerabilities](https://www.upguard.com/blog/vulnerability) and cyberattacks such as NetBIOS name service (NBNS) spoofing and [Main-in-the-Middle (MITM)](https://www.upguard.com/blog/man-in-the-middle-attack) attacks.

No Single Point of Failure
‍Whether it's ransomware, [malware](https://www.upguard.com/blog/malware), hardware failure, database error, or something else. If your data is important, then it should be backed up, at least one other secure location. ‍

Use a Firewall or Endpoint Protection
‍Most solutions will include a blacklist of known attacker IP addresses and their most used ports during attacks.

Use a Virtual Private Network (VPN)
[‍VPNs encypt and protect network traffic](https://www.upguard.com/blog/proxy-servers-vs-vpns).

Implement Virtual Local Area Networks (VLANs)
‍VLANs can be used to isolate internal network traffic

Use MAC Address Filtering
‍This can prevent unknown systems from accessing your network.

Port 445 is used by newer versions of SMB (after Windows 2000) on top of a TCP stack, allowing SMB to communicate over the Internet. This also means you can use IP addresses in order to use SMB like file sharing.

Reading
[UpGuard: What is an SMB Port + Ports 445 and 139 Explained](https://www.upguard.com/blog/smb-port)

Optional
[A+ Certification Cheat Sheet](https://gcit.enschool.org/ourpages/auto/2017/8/2/56105037/220%20901%20Cheat%20Sheet%202017.pdf)

Video
[Professor Messer: Microsoft Command Line Tools – CompTIA A+ 220-1002 – 1.4](https://www.professormesser.com/free-a-plus-training/220-1002/microsoft-command-line-tools/)


#Things I want to know more about
How come SMB protocol cannot use Port 3389 ?  3389 is a port to communicate between computers via RDP. 
How to tell which ports are active or susceptible for security risk? 
# Reading
## [SSH Protocol](https://www.ssh.com/ssh/protocol/)
* What is the Secure Shell (SSH) Protocol?
SSH protocol (also referred to as Secure Shell) is a method for secure remote login from one computer to another. It provides several alternative options for strong authentication, and it protects communications security and integrity with strong encryption. It is a secure alternative to the non-protected login protocols (such as [telnet](https://www.ssh.com/ssh/telnet), rlogin) and insecure file transfer methods (such as [FTP](https://www.ssh.com/ssh/ftp/)).

* What are the typical uses of the SSH protocol?
- Provide secure access for users and automated processes

- interactive and automated file transfers

- issuing remote commands

- managing a network infrastructure and other mission-critical system components.

* How does the SSH protocol work?
The protocol works in the client-server model, which means that the connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.


* How is the data kept safe when transmitted between the SSH client and server?
The traffic between the communicating parties is protected with industry-standard strong encryption algorithms (such as AES (Advanced Encryption Standard)), and the SSH protocol also includes a mechanism that ensures the integrity of the transmitted data by using standard hash algorithms (such as SHA-2 (Standard Hashing Algorithm)).

* What is SFTP?
SFTP (SSH File Transfer Protocol) is a secure file transfer protocol. It runs over the [SSH protocol](https://www.ssh.com/ssh/protocol). It supports the full security and authentication functionality of SSH.

SFTP has pretty much replaced legacy [FTP](https://www.ssh.com/ssh/ftp/) as a file transfer protocol, and is quickly replacing [FTP/S](https://www.ssh.com/ssh/ftp/ftps). It provides all the functionality offered by these protocols, but more securely and more reliably, with easier configuration. There is basically no reason to use the legacy protocols any more.

SFTP also protects against [password sniffing](https://www.ssh.com/attack/password-sniffing) and [man-in-the-middle attacks](https://www.ssh.com/attack/man-in-the-middle). It protects the integrity of the data using encryption and cryptographic hash functions, and autenticates both the server and the user.

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

* What is Windows Remote Desktop Connection?
 Windows Remote Desktop Connection tool gives users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving them full access to the tools and software installed on it.
* What is RDP?
The Remote Desktop Protocol allows remote users to see and use Windows on a device in another location. 

* What is the RDP port number?
3389
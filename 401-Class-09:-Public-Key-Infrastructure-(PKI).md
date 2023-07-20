## [What is Public Key Infrastructure (PKI)](https://www.ssh.com/pki/)

### Name the three main components which make up PKI.
* Certificate Authority (CA): The Certificate Authority is a trusted entity responsible for issuing and managing digital certificates. These certificates are used to verify the authenticity of entities like websites, servers, or individuals in a public key infrastructure.

* Public Key Infrastructure (PKI): PKI is the framework that manages the generation, distribution, and verification of digital certificates. It comprises various components, including CAs, registration authorities, certificate repositories, and certificate revocation lists.

* Digital Certificates: Digital certificates are electronic documents that bind a public key to a particular entity, such as a website or a person. They are issued by CAs and help ensure secure communication by allowing parties to authenticate each other's identities and establish encrypted connections.
### How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.
* PKI works like having a digital lock and key. When you connect to a website (let's say it's a shopping website), your browser asks the website's server to show its digital certificate. This certificate is like the website's ID card, showing it's a genuine and trusted website.

* Your browser checks this certificate with the help of special organizations called Certificate Authorities (CA). These are like super trustworthy security guards who verify and issue these certificates only to legitimate websites.

* Once your browser confirms that the website is genuine and trustworthy, it uses the public key from the website's certificate to create a secure and private channel to talk to the website's server. This private channel is like an encrypted tunnel that only you and the website can access.

### What is the main weakness of the PKI architecture?

* The main weakness of the PKI architecture is the reliance on Certificate Authorities (CAs) for trust. If a CA is compromised or issues certificates to malicious actors, it can lead to security vulnerabilities.

Videos
[Prof Messer Security+ PKI Components](https://www.youtube.com/watch?v=3yuad7_bszE)
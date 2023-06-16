[What is Group Policy and What Role Does It Play in Data Security](https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/)

1. What role does Group Policy play in Windows Active Directory?
- Group Policy is a crucial component of Windows Active Directory that allows administrators to manage configurations, enforce security policies, customize user environments, deploy software, and remotely administer computers across the network. It greatly simplifies administration, enhances security, and ensures consistency in managing Windows-based environments.

1. Name and describe different ways GPOs can benefit security.
- Enforcing Password Policies: GPOs can be used to enforce strong password policies across the network. Administrators can configure GPOs to set password complexity requirements, enforce regular password changes, and prevent the reuse of previous passwords. 
- Implementing Security Baselines: GPOs can be used to enforce security baselines and best practices across the network. Security baselines define a set of recommended security configurations, such as firewall settings, security options, audit policies, and more. 
- Restricting Software Execution: GPOs provide the ability to restrict the execution of unauthorized or potentially malicious software. Administrators can configure GPO settings to control the execution of specific file types, block the execution of certain applications, or restrict software installations to trusted sources. 

1. How can the acronym “LSDOU” help you figure out which policies are in effect?
- By understanding the "LSDOU" order, administrators can determine the sequence in which Group Policy settings are processed and which policies take precedence. When evaluating which policies are in effect for a particular computer or user, the Group Policy processing order starts from Local, then proceeds to Site, Domain, and finally the Organizational Unit level. The policies applied at the highest level take precedence over lower levels, allowing administrators to manage policies effectively and ensure the desired configurations are in effect.

## Videos
* [Wireless Standards](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/)\
* [Wireless Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/)
* [Wireless Encryption](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-encryption-n10-008/)
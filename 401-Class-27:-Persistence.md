[PowerShell Empire No Longer Maintained](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)

While no longer maintained by its original creator as of writing, PowerShell Empire has been forked many times and was used by nation state actors from 2015-2019. The PowerShell Empire project is now actively maintained by BC Security. As you read this article, take note of its original purpose as well as the tactical advantages offered to its users.

## What is one of the major advantages of PowerShell Empire?
- One of the major advantages of PowerShell Empire is its flexibility and ability to exploit Windows environments using PowerShell. PowerShell is a legitimate scripting language and administration tool used by system administrators for managing Windows systems. However, attackers can misuse PowerShell for malicious purposes due to its deep integration with the Windows operating system, allowing them to execute commands, scripts, and payloads directly in memory without writing to disk. This can help attackers evade traditional security measures like antivirus software.

## What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?
- APT29 (Cozy Bear), APT33 (Elfin), APT34 (OilRig), APT41, and others. The use of PowerShell Empire typically falls within the "Execution" phase of the Cyber Kill Chain, where attackers execute their malicious code on the target system.

## What are the four main components needed to pull off an attack using PS Empire?
- To pull off an attack using PowerShell Empire, four main components are typically needed:

Listener: A listener is a server component that waits for a connection from a compromised system. It listens for incoming connections and provides the attacker with control over the compromised system.

Stager: The stager is a lightweight initial payload that is used to establish the initial connection to the target system. It's often small and simple, designed to avoid detection by security tools.

Agent: Once the stager is executed on the target system, it establishes a connection to the listener. The agent is a more comprehensive payload that provides extended capabilities for the attacker, including executing commands, uploading and downloading files, and performing various tasks on the compromised system.

Module: Modules in PowerShell Empire are scripts or code snippets that perform specific tasks. They can be used by the attacker to carry out actions on the compromised system, such as reconnaissance, lateral movement, privilege escalation, and data exfiltration.

### Bookmark and Review
[Hacking with Empire – PowerShell Post-Exploitation Agent](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)
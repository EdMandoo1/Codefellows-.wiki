[Getting Started with Zed Attack Proxy](https://www.zaproxy.org/getting-started/)

## What are the three common stages of the Penetration Testing process and what tasks are performed at each one?
- **Planning and Preparation:**

Objective Definition: Clearly define the goals and scope of the penetration test. Determine what systems, applications, and networks will be tested and what's off-limits.
Gathering Information: Collect information about the target, such as IP addresses, domain names, network architecture, and any available documentation.
Rules of Engagement: Define the rules and boundaries for the penetration test to ensure that it's conducted safely and within legal limits.
**Attack Execution:**

Vulnerability Scanning: Use automated tools to identify potential vulnerabilities in the target system. These tools can help find weak points that attackers could exploit.
Exploitation: Attempt to exploit the identified vulnerabilities to gain unauthorized access or control over the target system.
Post-Exploitation: Once access is gained, explore the compromised system to gather further information, escalate privileges, and potentially establish persistent control.

**Analysis and Reporting:**

Evidence Collection: Document the steps taken during the penetration test, including vulnerabilities found, exploitation techniques used, and the extent of potential damage.
Risk Assessment: Evaluate the impact and likelihood of the identified vulnerabilities being exploited in a real-world scenario.
Report Generation: Compile a detailed report that outlines the findings, risks, and recommended actions to mitigate vulnerabilities. This report is usually intended for the organization's management and technical teams.

## Explain a “main-in-the-middle proxy” in non-technical terms.
- Imagine you're sending a secret message to your friend across a crowded room. You don't want anyone else to understand it, but you're worried that someone might try to intercept it. To prevent this, you ask another trustworthy friend to stand in the middle and relay the message to your friend. This intermediary friend makes sure that the message reaches its destination without being tampered with or understood by any eavesdroppers in the room. In the digital world, a "man-in-the-middle proxy" serves a similar purpose – it's a tool that stands between your device and the internet, safeguarding your communications from potential snoops.

## What are the 2 spiders available for use in ZAP?
-   Traditional Spider & Ajax Spider
## What situations are they best suited for?
- The traditional spider is best used for comprehensive scanning of web applications. It crawls through a website's structure, discovering links, pages, and functionalities. It's effective for getting a broad view of the application's attack surface and identifying potential vulnerabilities.
- The Ajax spider is specifically designed to handle more complex web applications that heavily rely on asynchronous technologies (like JavaScript). It's suited for applications with dynamic content and interactive features. The Ajax spider can effectively scan these applications and discover vulnerabilities that might not be apparent during a regular crawl.
Bookmark and Review
[Python Tools for Cyber](https://hackersonlineclub.com/python-tools/)
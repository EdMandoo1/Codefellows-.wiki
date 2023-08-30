[What is Burp Suite?](https://www.technipages.com/what-is-burp-suite)

## Explain how Burp Suite allows us to analyze web application traffic.
- The primary tool is a proxy designed to allow the analysis and editing of web traffic. The proxy can intercept web requests and responses and read and edit them in real-time before they reach their respective destinations. 

## What does the Repeater tool allow us to do with requests?
-  The Repeater tool allows users to manually modify and send HTTP requests to a web application, observing the responses in real-time. 

## Why might this be a useful tool for an attacker?
- Exploiting Vulnerabilities: Attackers might use the Repeater tool to craft and test malicious payloads, such as SQL injection or cross-site scripting attacks, with the intent of exploiting vulnerabilities and compromising the application's security.

Session Hijacking: Attackers might manipulate session-related parameters in an attempt to hijack user sessions and gain unauthorized access to accounts or sensitive information.

Authentication Bypass: By manipulating authentication-related parameters, attackers could attempt to bypass authentication mechanisms and gain unauthorized access to the application.

Data Extraction: Attackers might use the Repeater tool to send crafted requests to extract sensitive data from the application, such as customer information or proprietary data.
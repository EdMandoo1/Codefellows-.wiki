[Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)

## Explain how a cross-site scripting attack works in non-technical terms.
-  Imagine you're visiting a website, and that website allows users to leave comments. Now, a hacker might take advantage of this by posting a seemingly harmless comment that contains some malicious code. This code can be anything from simple messages to more complex instructions. When other users visit the same page and see that comment, the malicious code gets executed in their web browsers without their knowledge. This can lead to all sorts of problems, from displaying fake content to stealing sensitive information like login credentials or personal data.
## What are the three types of XSS attacks?
-  Stored XSS: This is when the malicious code is permanently stored on a website's server. Whenever someone visits a page with that code, the browser runs it, potentially causing harm.

Reflected XSS: In this case, the malicious code is embedded in a link or a URL. When someone clicks on that link, the code is sent to the website's server, which then sends it back to the user's browser, running it there.

DOM-based XSS: This type is a bit trickier. It involves manipulating the Document Object Model (DOM) of a web page. The attacker changes the way the page behaves by altering the HTML or JavaScript code.
## If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
- If an attacker successfully exploits an XSS vulnerability, they can do a variety of harmful things. They might steal sensitive information like usernames, passwords, or credit card details. They could also impersonate the user, perform actions on their behalf, or even spread malware to infect other users.
## What are some security controls that can be implemented to prevent XSS attacks?
- Input Validation: Websites should carefully validate and sanitize any input received from users, like comments or form submissions, to remove or neutralize any potentially harmful code.

Output Encoding: Before displaying any user-generated content on a web page, websites should encode it properly to ensure that even if there's malicious code, it won't execute in the browser.

HTTP Security Headers: Implementing security headers like Content Security Policy (CSP) can help restrict the sources from which a page can load content, making it harder for attackers to inject malicious scripts.

Regular Security Updates: Keep software, especially plugins and libraries, up to date to minimize vulnerabilities.

User Education: Teach users about safe browsing habits and how to recognize suspicious links or content.
Bookmark and Review
[Security Report for In-Production Web Applications](https://www.rapid7.com/globalassets/_pdfs/whitepaperguide/rapid7-tcell-application-security-report.pdf)
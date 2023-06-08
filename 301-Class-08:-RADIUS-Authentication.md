[Computer Network - AAAA (Authentication, Authorization, Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
- AAA (Authentication, Authorization, Accounting) is a standard-based framework used to control who is permitted to use network resources (through authentication), what they are authorized to do (through authorization), and capture the actions performed while accessing the network (through accounting). 

1. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
- Verify network connectivity: Ensure that there is proper network connectivity between the ACS server and the user requesting authentication. Check for any network issues or firewall configurations that may be blocking communication.

- Check ACS server status: Verify the ACS server's status to ensure it is running and operational. Check for any error messages or warnings that may indicate issues with the server.

- Review authentication settings: Double-check the authentication settings and configurations on the ACS server. Ensure that the correct authentication protocols (such as RADIUS, TACACS+) are enabled and properly configured.

- Verify user credentials: Confirm that the user is providing the correct credentials for authentication. Check if there are any typos or incorrect information in the username or password.

- Check user account status: Ensure that the user account is active and not locked or disabled. Verify if there are any account restrictions or policies in place that may prevent successful authentication.

Review AAA server group settings: If using multiple ACS servers in a server group, verify the server group configuration. Ensure that the ACS server is correctly added to the server group and properly prioritized for authentication.

Monitor ACS server logs: Examine the ACS server logs to identify any error messages or warnings related to the authentication failure. The logs may provide insights into the cause of the issue.

Test with different users and devices: Attempt authentication with different user accounts and devices to determine if the issue is specific to a particular user or device. This can help isolate the problem.

Check for ACS server software updates: Verify if there are any available software updates or patches for the ACS server. Updating the server software can sometimes resolve known issues or bugs related to authentication.

* Reference: http://vapenik.s.cnl.sk/sec/CCNA%20Security%20prednasky/en_CCNAS_v11_Ch03.pdf

1. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
- The NAS determines the ISP domain to which a user belongs based on the username entered by the user at login. AAA manages users in the same ISP domain based on the users' access types. ![](https://techhub.hpe.com/eginfolib/networking/docs/switches/5510hi/5200-0019b_security_cg/content/images/image8.png)
Reference: https://techhub.hpe.com/eginfolib/networking/docs/switches/5510hi/5200-0019b_security_cg/content/471723743.htm#:~:text=The%20NAS%20determines%20the%20ISP,by%20the%20user%20at%20login.&text=AAA%20manages%20users%20in%20the,MAC%20authentication%20to%20come%20online.

[Authentication Methods](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)
[Defense in Depth](https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/)

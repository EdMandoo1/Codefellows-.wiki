[The Pros and Cons of Network Intrusion Detection Systems](https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

## List 2 differences between firewalls and an IDS?
* Function and Purpose:

* Firewalls: Firewalls act as a barrier between a trusted internal network and an untrusted external network (usually the internet). They enforce access control policies, allowing or denying traffic based on predetermined rules. Firewalls work at the network layer (Layer 3) or transport layer (Layer 4) of the OSI model and are primarily concerned with preventing unauthorized access and protecting the network from external threats.

* Intrusion Detection System (IDS): IDS, on the other hand, is designed to monitor network or system activity and identify suspicious or malicious behavior. It analyzes network packets or system logs to detect potential security breaches or attacks. IDS doesn't block or prevent traffic like firewalls; instead, it raises alerts for further investigation or response by security administrators.

* Response Capability:

* Firewalls: Firewalls are primarily concerned with access control and traffic filtering. They can be set up to block certain types of traffic based on rules, but their response is limited to predefined actions (allow, deny, or drop).

* Intrusion Detection System (IDS): IDS, being an intrusion detection mechanism, does not have the ability to block or prevent traffic like firewalls. It's a passive monitoring system that detects and alerts about potential intrusions or attacks but relies on other security mechanisms (like firewalls or routers) to take action based on the alerts.

* ## Under what circumstances would you choose a network-based IDS over a host-based IDS?
* * The choice between a network-based IDS (NIDS) and a host-based IDS (HIDS) depends on the specific security requirements and the environment in which they are deployed.

* Network-based IDS (NIDS): NIDS is implemented at a strategic point within the network to monitor and analyze traffic passing through that point. Some reasons to choose NIDS over HIDS include:

* Centralized Monitoring: NIDS can provide a centralized view of network traffic, making it easier to monitor and analyze activities across multiple hosts and subnets.
* Detecting External Threats: NIDS is well-suited for detecting external threats that may not be visible at the host level. It can spot suspicious traffic from malicious sources before it reaches individual hosts.
* Scalability: NIDS can be more scalable in large network environments as it can cover multiple hosts without requiring installations on each individual system.
* Host-based IDS (HIDS): HIDS is deployed on individual hosts or endpoints to monitor the activities specific to that host. Some situations where HIDS might be preferred are:

* Insider Threat Detection: HIDS is better at detecting insider threats and unusual activities on a specific host, which may not be visible from the network perspective.
* Enhanced Visibility: HIDS can provide more detailed information about the activities and logs on the host itself, giving deeper insights into local events.
* Protection for Unmanaged Devices: In scenarios where certain devices cannot be protected by a network-based solution (e.g., standalone laptops or BYOD devices), HIDS becomes a valuable defense layer.

## Name 3 major drawbacks of a NIDS?
* Encrypted Traffic Inspection: NIDS faces challenges when dealing with encrypted traffic. As it cannot see the contents of encrypted packets, it may miss detecting certain types of attacks or malicious activities that are hidden within encrypted communication.

* Network Overhead: Implementing NIDS can introduce network overhead, especially in high-traffic environments. The NIDS needs to inspect and analyze all incoming and outgoing traffic, which may lead to latency and performance issues.

* False Positives and Negatives: NIDS can generate false positives (alerting on benign activities) and false negatives (failing to detect actual threats). The accuracy of NIDS greatly depends on the quality of its rule sets and the tuning performed, which can be a complex and ongoing process.

* Despite these drawbacks, NIDS remains a valuable security tool, but it should be complemented with other security measures like HIDS, firewalls, and encryption to create a comprehensive defense-in-depth strategy.
Videos
[Network Intrusion Detection and Prevention - CompTIA Security+ SY0-501 - 2.1](https://www.youtube.com/watch?v=hEgWPWIuq_s&ab_channel=ProfessorMesser)
1. How can one host within a VPC any services that need to be public?
- A VPC will have a dedicated subnet and VLAN that are only accessible by the VPC customer. This prevents anyone else within the public cloud from accessing computing resources within the VPC – effectively placing the "Reserved" sign on the table. The VPC customer connects via VPN to their VPC, so that data passing into and out of the VPC is not visible to other public cloud users.

1. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
- Private : Application Servers, Database servers, Internal Load balancers, Private DNS servers, Private storage/file servers
- Public : Web servers, load balancers, API gateways, Content Delivery Networks (CDN), Public DNS services, Publicly accessible databases. 

1. What are the trade-offs of using a VPC vs traditional infrastructure?
- If you need to establish a connection between your company’s corporate network and isolated resources in the cloud (or behind a firewall), a VPN is what you need. On the other hand, if you’re looking to securely isolate resources within a public cloud, a VPC is the answer. 

[What is a Virtual Private Cloud?](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)
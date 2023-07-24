[AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

## Explain the levels of abstraction in AWS to someone without a technical background.
* Imagine AWS as a set of building blocks that allow you to create and manage different types of services and applications without worrying about the underlying technical complexities. Each level of abstraction represents a different level of detail and control over the services you use:

Physical Infrastructure: This is the foundational layer, representing the actual physical servers, networking equipment, and data centers that power AWS. At this level, you have very low-level control, but it requires significant technical expertise to manage.

Compute Services: This layer abstracts the physical infrastructure and provides virtual computing resources. Users can launch and manage virtual servers (EC2 instances) without having to deal with physical hardware.

Managed Services: This level abstracts even more complexity by providing fully managed services for specific tasks, such as databases, storage, analytics, and machine learning. Here, you can use these services without worrying about the underlying infrastructure or software.

Application Services: This is the highest level of abstraction, where you can focus solely on building applications without managing any infrastructure or software. AWS provides various application services, like AWS Lambda, that allow you to deploy code without worrying about servers.

## What are the control plane and data plane responsible for in container abstraction?
* In container abstraction, the control plane and data plane are responsible for different aspects of container management:

Control Plane: The control plane is like the brains of container management. It handles the orchestration, scheduling, and coordination of containers. It makes decisions about where to place containers, how many replicas to run, and how to scale the application. Popular container orchestrators like Kubernetes and Amazon ECS (Elastic Container Service) manage the control plane.

Data Plane: The data plane is like the physical body of container management. It handles the actual execution of containers, managing their lifecycle, and ensuring they run efficiently. It is responsible for routing incoming traffic to the correct containers and managing container health. The data plane executes the decisions made by the control plane.

## Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
* AWS Lambda falls into the Application Services layer of abstraction in AWS. It is a unique service because it allows you to run your code without managing any servers or infrastructure. You simply upload your code to Lambda, and it automatically takes care of scaling, managing the compute resources, and handling incoming requests.

What makes AWS Lambda special is its serverless nature. You only pay for the actual compute time your code consumes, rather than paying for continuously running servers. This makes it highly cost-effective, especially for applications with sporadic or low-traffic workloads. AWS Lambda is often used for event-driven applications, real-time data processing, and building serverless architectures, offering developers a simple and efficient way to run code without the burden of server management.

Review: 
[13 Compliance Frameworks for Cloud-based Orgs](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)
[Cloud Security Alliance (CSA)](https://cloudsecurityalliance.org/)
[Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)
[CSA Security Guidance for Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)
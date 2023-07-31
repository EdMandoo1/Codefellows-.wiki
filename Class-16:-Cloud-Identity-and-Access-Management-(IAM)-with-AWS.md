[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

## What were the three commands used for the attack? 
* Get Credentials - Obtained security credentials know as ****-WAF-Role account (an IAM account) for an elevated role access AWS web application firewall (WAF)
* List Buckets - Used the above credentials to list files and folders (aka S3 buckets)
* Download Files- Used the account to download files that were accessible by the credentials. 

## What misconfiguration of AWS components allowed the attacker to access sensitive data?
* The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance/
ECS task *metadata* using Server-side Request Forgery (SSRF) and call the metadata service endpoint using
http://169.254.169.254/iam/security-credentials command
The endpoint must have returned a role (according to the indictment ‘*****-WAF-Role’)

## What are two of the AWS Governance practices that could have prevented such attack?
* Review all access paths and permissions from human identities or non-human identities (e.g., ec2
	 machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management 		
	 (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data.
* Use CloudTrail, CloudWatch, and/or AWS lambda services to review and automate specific actions
	 taken on S3 resources.
* Scope the permissions of each role to enable access only to the AWS resources required. The 	 	
	 “WAF” role described above did not require access to list S3 buckets “in the normal course of 	 	
	 business” (according to the indictment).
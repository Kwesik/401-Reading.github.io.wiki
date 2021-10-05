# AWS 

The reading for today is to look at AWS and what options it offers to potential users.  AWS is a powerful tool for the cloud, but it’s important to know what to expect from AWS and what AWS is leaving up to you as the user.  

AWS responsibility “Security of the Cloud” - AWS is responsible for protecting the infrastructure that runs all of the services offered in the AWS Cloud. This infrastructure is composed of the hardware, software, networking, and facilities that run AWS Cloud services.

Customer responsibility “Security in the Cloud” – Customer responsibility will be determined by the AWS Cloud services that a customer selects. This determines the amount of configuration work the customer must perform as part of their security responsibilities. For example, a service such as Amazon Elastic Compute Cloud (Amazon EC2) is categorized as Infrastructure as a Service (IaaS) and, as such, requires the customer to perform all of the necessary security configuration and management tasks. Customers that deploy an Amazon EC2 instance are responsible for management of the guest operating system (including updates and security patches), any application software or utilities installed by the customer on the instances, and the configuration of the AWS-provided firewall (called a security group) on each instance. For abstracted services, such as Amazon S3 and Amazon DynamoDB, AWS operates the infrastructure layer, the operating system, and platforms, and customers access the endpoints to store and retrieve data. Customers are responsible for managing their data (including encryption options), classifying their assets, and using IAM tools to apply the appropriate permissions.

Amazon created instance or what is most commonly referred to as virtual machines in 2006 in two different versions Elastic Compute Cloud or EC2 at the same time they created Lightsail which was an entry level cloud for developers, small business, and students.

Abstractions are broken down by levels of physical server, virtual machines, container, functions.


Shared Responsibility Model - Amazon Web Services (AWS)

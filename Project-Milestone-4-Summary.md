# Project Summary

## Overview

Tech Savvy Solutions undertook a project to design and implement a secure and functional cloud environment using AWS services. The goal was to create a resilient infrastructure that could support the company's operations while ensuring robust security measures were in place to protect sensitive data and resources. This environment consists of a public web server, a public bastion host, and a private application server, all of which are running on EC2 instances within a VPC. The project also involved the integration of additional AWS services to enhance security, data management, and disaster recovery.

## Updated Solutions Diagram

![IMG_F20AD25DA8F0-1](https://github.com/user-attachments/assets/5cea124b-4038-46bb-9b4c-ef4481a441a9)

This solutions Diagram shows our updated functional cloud environment after the realizations that we had between Milestones 3 and 4. We realized that we would have access to roles on IAM, so we made a Firewall and implemented S3 bucket versioning to bolster security. The AWS Security Hub would notify user groups and roles with administrative access that suspicious activity was occurring and depending on whether the activity was internal or external (within application server or web server) on of either the S3 bucket versioning or Firewall would be updated. All the services are connected through the VCP. We hoped that we could use Cloud Trails to keep logs of all the activity but were unable to do so. We also hoped to automate this entire process, but were not able to do so either given how quickly we had to pivot the scope of our project. We hope to implement these in the future. 

## EC2 Instances

The environment includes three key EC2 instances:
- **Public Web Server:** Hosts the company's web applications, making them accessible to users over the internet.
- **Public Bastion Host:** Serves as a secure gateway for administrators to access the private application server.
- **Private Application Server:** Operates behind the scenes, processing application logic and connecting to other internal services.

<img width="1159" alt="Screenshot 2024-08-27 at 2 33 19 PM" src="https://github.com/user-attachments/assets/17370e64-c9f5-4b68-84be-9e47d7ebd4aa">

These instances are all within a VPC, ensuring that network traffic is controlled and secure.

## S3 Buckets with Versioning

S3 buckets were configured for data storage and are essential for backup and disaster recovery strategies. To further enhance security and protect against data loss:
- **Versioning:** Enabled on the S3 buckets to maintain multiple versions of objects, which allows for recovery from accidental deletions or overwrites. This feature is particularly useful in maintaining data integrity and ensuring that critical information can be restored if needed.

<img width="1051" alt="Screenshot 2024-08-27 at 2 35 57 PM" src="https://github.com/user-attachments/assets/a0dc7f70-1b32-4270-aa50-0dd4169a4fe5">

## AWS Security Hub

To bolster the security of the cloud environment, AWS Security Hub was integrated:
- **Security Monitoring:** Security Hub performs continuous, automated security checks on the environment, identifying potential vulnerabilities and providing actionable insights.
- **Integration with VPC:** Security Hub was connected to the VPC through a VPC endpoint, ensuring that security data and findings are transmitted securely within the AWS network.

## Conceptual Implementation of KMS and IAM

Initially, the project aimed to implement a key management system using AWS Key Management Service (KMS) and Identity and Access Management (IAM) to control access based on user roles. However, due to limitations associated with the AWS student account, the following conceptual implementations were considered:
- **KMS:** Planned to manage encryption keys for data at rest within S3 buckets and other services.
- **IAM:** Intended to create roles and policies to control access to these keys, ensuring that only authorized users could perform encryption and decryption tasks.

Although these features couldn't be practically implemented due to account restrictions, the conceptual framework provided a solid understanding of how these services would be used in a fully enabled AWS environment.

## Firewall and Network Security

In the absence of the ability to use AWS Firewall Manager due to account restrictions, alternative measures were taken:
- **Network ACLs:** Configured within the VPC to act as a basic firewall, filtering traffic based on rules that allow or deny specific IP addresses. This ensured that only traffic from trusted sources could access the resources within the VPC.

## Conclusion

The project successfully established a secure cloud environment for Tech Savvy Solutions, even within the constraints of a limited AWS account. By integrating EC2, S3 with versioning, and AWS Security Hub, the environment provides a strong foundation for the company's operations. Although the original plan to implement KMS and IAM was curtailed, the conceptual work laid important groundwork for future security enhancements when full access to these services is available. The comprehensive testing plan developed for this environment ensures that it meets the necessary security, performance, and reliability standards, positioning Tech Savvy Solutions for success in the cloud.

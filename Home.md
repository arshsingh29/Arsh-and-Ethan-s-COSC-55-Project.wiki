# Tech Savvy Solutions Cloud Security Project

## Overview

Welcome to the Tech Savvy Solutions Cloud Security Project! This project focuses on creating a secure cloud environment for a fictional company, Tech Savvy Solutions, using Amazon Web Services (AWS). The environment is designed to protect sensitive data, ensure compliance, and manage access effectively. The key focus areas include Key Management, Data Versioning, and Security Monitoring, all while adhering to best practices in cloud security.

## Table of Contents

### Milestone 1
* [Module 1](https://github.com/arshsingh29/Arsh-and-Ethan-s-COSC-55-Project/wiki/Module-1)
* [Resources](https://github.com/arshsingh29/Arsh-and-Ethan-s-COSC-55-Project/wiki/Resources)

### Milestone 2
* [Deployment Plan](https://github.com/arshsingh29/Arsh-and-Ethan-s-COSC-55-Project/wiki/Deployment-Plan)
* [Solutions Diagram](https://github.com/arshsingh29/Arsh-and-Ethan-s-COSC-55-Project/wiki/TechSavvy-Solutions-Diagram)

### Milestone 3
* [Project Milestone 3](https://github.com/arshsingh29/Arsh-and-Ethan-s-COSC-55-Project/wiki/Project-Milestone-3)

### Milestone 4
* [Project Milestone 4](https://github.com/arshsingh29/Arsh-and-Ethan-s-COSC-55-Project/wiki/Project-Milestone-4)
* [Project Milestone 4 Summary](https://github.com/arshsingh29/Arsh-and-Ethan-s-COSC-55-Project/wiki/Project-Milestone-4-Summary)
* [Project Milestone 4 Testing Plan](https://github.com/arshsingh29/Arsh-and-Ethan-s-COSC-55-Project/wiki/Project-Milestone-4-Testing-Plan)

## Project Goals

1. **Implement a Key Management System (KMS)**: Secure sensitive data using role-based access and encryption keys.
2. **Utilize AWS Services to Bolster Security**: Deploy additional services like S3 versioning, AWS Security Hub, and a Firewall (WAF) to enhance security.
3. **Maintain a Secure VPC**: Ensure all services and instances communicate within a secure, isolated network environment.
4. **Document Conceptual Implementation**: Due to account restrictions, we pivoted to focus on a conceptual understanding of services like IAM and CloudTrail, with an emphasis on how these tools would be used in a fully enabled environment.

## Project Structure

### 1. **AWS Security Hub**
   - **Purpose**: Automate security checks and provide a centralized view of security alerts.
   - **Implementation**: Linked Security Hub to our VPC using an Endpoint. While full integration with EC2 instances via CLI was restricted, we conceptualized how this would enhance security monitoring.

### 2. **S3 Versioning**
   - **Purpose**: Provide disaster recovery and mitigate internal risks by keeping copies of data.
   - **Implementation**: S3 buckets were linked to our VPC, with versioning enabled to allow for easy recovery of previous data versions. We envisioned how this could be integrated with our application server and the Security Hub.

### 3. **Firewall (WAF)**
   - **Purpose**: Protect against external threats by filtering traffic.
   - **Implementation**: Due to restrictions, we created a basic 'impromptu firewall' using Network ACLs in the VPC to simulate how a firewall would block unauthorized access. 

### 4. **IAM (Conceptual)**
   - **Purpose**: Manage access to AWS resources through roles and policies.
   - **Conceptual Approach**: While actual implementation was restricted, we outlined how IAM would be used to manage encryption keys, enforce role-based access control, and enhance security through policies, MFA, and audit logging.

### 5. **CloudTrail (Conceptual)**
   - **Purpose**: Monitor and log all user activity within the AWS environment.
   - **Conceptual Approach**: Similar to IAM, we documented how CloudTrail would provide comprehensive audit logs, monitor key management activities, and ensure compliance with security policies.

## Challenges and Solutions

### **Account Restrictions**
- Our AWS student account imposed significant limitations, particularly on IAM and CloudTrail, which are crucial for key management and security monitoring.
- **Solution**: We shifted our focus to conceptual understanding and hypothetical implementations while still exploring other AWS services that could be practically deployed.

### **Security Integration**
- Integrating all security services within the VPC was complex, given the restrictions.
- **Solution**: We connected what services we could and documented how full integration would work in a less restrictive environment.

## Conclusion

Despite the challenges posed by account restrictions, this project provided a valuable learning experience in cloud security. We explored key AWS services, enhanced our understanding of secure cloud architecture, and documented our conceptual approach to key management and security monitoring. This project lays the foundation for future work in more fully enabled environments.

## Future Work

1. **Full Implementation of IAM and CloudTrail**: Once full access is available, implement IAM roles and CloudTrail logging as initially planned.
2. **Advanced Firewall Configuration**: Implement a fully-featured AWS WAF for more comprehensive protection.
3. **Automation of Security Alerts**: Expand the use of AWS Security Hub to automate responses to security threats.




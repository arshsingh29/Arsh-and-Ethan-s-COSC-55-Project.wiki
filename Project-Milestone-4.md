# Disclaimer

A lot happened between milestones 3 and 4. After milestone 3, we thought that we could confidently work with a key management system to solve the issue of securing keys based on roles using KMS and IAM. We quickly realized that IAM was extremely restrictive, along with many other services in the environment, given our account permissions. We quickly had to pivot the focus of our project. We still wanted to involve elements of our past ideas, and this milestone will reflect that. We will discuss how we planned to use the mentioned services to implement a key management service for Tech Savvy Solutions, but in addition, we tried to implement additional services that would bolster the overall security of the organization both internally and externally. We decided that S3 versioning would handle internal vulnerabilities, while a firewall would thwart external threats. We wanted to use a Security Hub that would inform administrators of any type of threat–internal or external. We wanted to implement this in such a way that all services would work in harmony with our VPS and EC2 instances but soon found out that our lack of permissions and inability to create roles hindered our ability to do so. Nonetheless, we hope that this guide covers the conceptual implementation of the services required to protect against internal and external threats while also acknowledging what we had worked on milestones 1-3 without completely abandoning it. :)

---

## AWS Security Hub

We created a Security Hub Endpoint that linked our Security Hub to our VPC. This allows us to bolster our security by performing automated security checks on our environment.

<img width="613" alt="Screenshot 2024-08-27 at 12 58 12 PM" src="https://github.com/user-attachments/assets/42d4ac9e-36c4-45b1-90a2-5d58146f3a7d">

We created a Security Hub Endpoint that linked our Security Hub to our VPC. This allows us to bolster our security by performing automated security checks on our environment.

<img width="599" alt="Screenshot 2024-08-27 at 1 00 15 PM" src="https://github.com/user-attachments/assets/5b71351d-74f1-4b3e-92c4-fb492a92801a">

We wanted to be able to access our Security Hub by using the CLI and then running the script `aws securityhub get-findings` to get findings from the Security Hub. However, it required us to have an AWS Access Key, which we could only achieve through the IAM role permission for Security Group readability, which we unfortunately did not have.

<img width="576" alt="Screenshot 2024-08-27 at 1 02 59 PM" src="https://github.com/user-attachments/assets/afdfb8d2-d38e-41ed-ac5e-e5d7db4af9cd">

---

## S3

We earlier created S3 buckets for our environment for data storage. We thought that we could use these buckets for the storage of logs or updates from the Security Hub, but since we are not able to fully access the Security Hub, we simply linked the buckets through endpoints with the VPC.

<img width="609" alt="Screenshot 2024-08-27 at 1 05 49 PM" src="https://github.com/user-attachments/assets/b7341185-7062-48ff-b08a-dac09f47950d">

We considered multiple uses for these buckets and what would be most relevant for our purposes. We decided that versioning would work well. Essentially, this would create copies of data and store it in the S3 buckets for the purpose of disaster recovery.

<img width="582" alt="Screenshot 2024-08-27 at 1 07 00 PM" src="https://github.com/user-attachments/assets/e1a247ad-623e-49a1-934c-beb432f51a42">

<img width="602" alt="Screenshot 2024-08-27 at 1 11 11 PM" src="https://github.com/user-attachments/assets/52d6ae31-5e7c-444b-ad28-0c9de544dc47">

When I upload two files of the same name, even if they include different content, the previous version of the file is saved and kept. This measure of protection allows for reverting to previous versions in case of an accidental overwrite. Hypothetically, if we created a user group with roles that included administrative permissions that allowed writing of existing files in the S3 buckets, this measure would help mitigate internal vulnerabilities.

This process could also be done in the AWS CLI using this command: `aws s3 cp s3://your-bucket-name/myfile.txt --version-id <version-id> myfile-restore.txt`. This would restore back to a previous version. The version ID can be found within the S3 console.

Since the S3 bucket is connected to the VPC along with the EC2 instances, if a change is accidentally made within a file in the Application Server, we envision that the Security Hub would notify administrators, who would check the S3 bucket versions to revert back to the original file system to mitigate the risk. Unfortunately, we were unable to execute due to restrictions, but the vision was there. :)

---

## Firewall (WAF)

When thinking of additional services that we could include, we thought that a firewall was imperative to protect TCS.

<img width="604" alt="Screenshot 2024-08-27 at 1 14 54 PM" src="https://github.com/user-attachments/assets/2375146f-64af-4ed8-a27b-886adedf0d7a">

However, when trying to enter the Firewall Manager, we quickly realized that we did not have the required permissions to work with a firewall, so we decided to create our own "impromptu firewall" by filtering network ACLs.

We switched over to the VPC console to access the Network ACL security groups to do this. When looking at the inbound rules, it initially looked like this:

<img width="605" alt="Screenshot 2024-08-27 at 1 15 13 PM" src="https://github.com/user-attachments/assets/8beb87f1-f1e9-4868-9de1-419a7494b0e6">

As you can see, it currently allows all current traffic, but a firewall should restrict actions based on a ruleset. So we decided that only users on the authorized device should be able to pass through the firewall, so we changed the rule to users that are using devices used by the organization. There would be a CIDR block specific to TCS. Since TCS is fictional, if the block looked like `100.000.0/12`, the rule would look like this:

<img width="608" alt="Screenshot 2024-08-27 at 1 15 34 PM" src="https://github.com/user-attachments/assets/060cdf8e-17c8-42d8-8a12-aa01ea44be2f">

This would allow SSH from the CIDR block from TCS, essentially creating a firewall with one rule. A real firewall would be much more complex and handle other threats such as BeEF and SQL Injections.

---

## IAM

### What is IAM?

IAM is a service offered by AWS that allows administrators to control who can access specific resources within an AWS environment and what actions they can perform. This service provides the necessary tools to create and manage AWS users and groups, as well as assign permissions through roles and policies. IAM is fundamental to ensuring that only authorized users have access to sensitive resources, thereby mitigating the risk of security breaches.

### Usage in Our Project

In our project, the goal was to create a key management system with specific permissions assigned to different roles. Ideally, IAM would have been used to define roles corresponding to various levels of access, such as administrative access for creating and managing encryption keys and restricted access for users who only need to use these keys for encryption and decryption tasks. By using IAM roles and policies, we would have ensured that each user had the appropriate level of access, thus maintaining security and compliance with best practices.

### Why We Can't Use IAM

<img width="608" alt="Screenshot 2024-08-27 at 1 16 24 PM" src="https://github.com/user-attachments/assets/ac568a4a-ac66-4f74-9fe2-e55680f0fa3b">

Unfortunately, due to the permissions associated with the AWS student account we are using, we were unable to create roles in the IAM console. The limitations of this account type, likely designed to prevent excessive resource usage or administrative changes, restrict our ability to fully leverage IAM’s capabilities. This restriction has forced us to adjust our project approach, focusing more on the conceptual understanding of IAM rather than its practical implementation.

### Features We Would Have Used in IAM

If unrestricted access were available, we would have utilized the following IAM features for key management:

- **Role-Based Access Control (RBAC):** To assign specific permissions to different roles, ensuring that only authorized users can create, manage, or use encryption keys.
- **Policies:** To define precise permissions at a granular level, controlling who can perform actions such as key creation, rotation, and deletion.
- **Multi-Factor Authentication (MFA):** To add an additional layer of security for users with access to key management functions.
- **Audit Logging:** To track changes made to IAM roles and policies, ensuring transparency and accountability.

---

# Conclusion

The limitations of our AWS student account have necessitated a shift in the focus of our project, from practical implementation to conceptual understanding. While we are unable to use IAM and CloudTrail directly, this exercise has highlighted the critical roles these services play in securing cloud environments and managing access to sensitive resources. In a fully enabled AWS environment, IAM and CloudTrail would be indispensable tools for setting up and monitoring a secure key management system. Despite the constraints, this project has provided valuable insights into the architecture and usage of these services, which will inform future projects when full access is available.

The screenshots provided in the document illustrate the issues we encountered when attempting to access IAM and CloudTrail features, confirming that these services are restricted on our AWS student account. This limitation underscores the importance of understanding both the capabilities and constraints of the tools available in any given cloud environment.

 
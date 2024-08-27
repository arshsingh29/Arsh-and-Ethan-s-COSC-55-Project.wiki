# Comprehensive Testing Plan for Tech Savvy Solutions Cloud Environment

## DISCLAIMER

This testing plan is purely hypothetical. We wrote most of this plan that this environment would be fully functional but that unfortunately is not the case due to how quickly we had to switch the scope of our project after realizing that most of it would not be functional :( As a result, this is a barebones testing plan that we would implement if we had the permissions and assistance required to do so.

## 1. Introduction

This testing plan aims to ensure that the cloud environment for Tech Savvy Solutions is secure, reliable, and fully functional. The environment includes several AWS services, such as EC2 instances (web server, bastion host, application server), S3 buckets, a VPC with various subnets, Security Hub, and more. The plan will cover functional testing, security testing, performance testing, and disaster recovery testing.

## 2. Testing Objectives

- **Verify Connectivity**: Ensure all servers and instances can communicate as intended within the VPC.
- **Validate Security Configurations**: Confirm that all security measures (e.g., security groups, IAM roles, firewall rules) are correctly implemented.
- **Test Data Integrity**: Verify that data stored in S3 buckets, particularly with versioning enabled, can be retrieved and restored.
- **Ensure Performance Standards**: Confirm that the environment can handle expected loads without degradation in performance.
- **Disaster Recovery**: Ensure that backups and disaster recovery mechanisms are working correctly.

## 3. Testing Scope

The testing will cover the following components:

- **EC2 Instances**: Public web server, bastion host, and private application server.
- **S3 Buckets**: With versioning enabled for disaster recovery.
- **VPC and Subnets**: Network configuration including security groups, NACLs, and routing.
- **Security Hub**: Monitoring and alerts.
- **IAM**: Role-based access control (conceptual).

## 4. Test Environment Setup

1. **Network Configuration**:
   - VPC with public and private subnets.
   - Security groups configured to control traffic between instances.
   - Network ACLs configured for additional security layers.

2. **Instances**:
   - EC2 instances set up with the necessary roles and permissions.
   - S3 buckets linked to the VPC using endpoints.

3. **Monitoring Tools**:
   - AWS Security Hub enabled and configured.
   - CloudWatch and CloudTrail (conceptual) for logging and monitoring.

## 5. Test Cases

### 5.1 Connectivity Testing

#### Test Case 1: Verify Public Server Accessibility

- **Objective**: Ensure that the public web server is accessible from the internet.
- **Steps**:
  1. Use a web browser to access the public IP of the web server.
  2. Confirm that the server responds with the expected web page.
- **Expected Result**: The web page loads successfully without errors.

#### Test Case 2: Verify Private Server Accessibility via Bastion Host

- **Objective**: Ensure that the private application server is accessible only through the bastion host.
- **Steps**:
  1. SSH into the bastion host using an authorized key.
  2. From the bastion host, SSH into the private application server.
- **Expected Result**: Successful SSH connection to the private application server.

#### Test Case 3: Test Inter-Server Communication

- **Objective**: Ensure that the web server can communicate with the application server.
- **Steps**:
  1. Send a request from the web server to the application server (e.g., using `curl`).
  2. Confirm that the application server processes the request and sends a response.
- **Expected Result**: The application server responds correctly.

### 5.2 Security Testing

#### Test Case 4: Validate Security Group Rules

- **Objective**: Ensure that security group rules are correctly applied.
- **Steps**:
  1. Attempt to access the web server from an unauthorized IP.
  2. Attempt to access the application server directly from the internet.
- **Expected Result**: Unauthorized access attempts are blocked.

#### Test Case 5: Verify IAM Role Restrictions

- **Objective**: Ensure that IAM roles restrict access as intended (conceptual).
- **Steps**:
  1. Attempt to perform actions restricted by IAM policies using different user roles.
- **Expected Result**: Actions are allowed or denied based on the IAM role's permissions.

#### Test Case 6: Test S3 Bucket Security

- **Objective**: Ensure that S3 buckets are only accessible within the VPC.
- **Steps**:
  1. Attempt to access the S3 bucket from an instance outside the VPC.
  2. Attempt to access the S3 bucket from within the VPC.
- **Expected Result**: Access is blocked from outside the VPC and allowed within the VPC.

### 5.3 Data Integrity and Disaster Recovery Testing

#### Test Case 7: Verify S3 Versioning

- **Objective**: Ensure that file versions are correctly stored and can be restored.
- **Steps**:
  1. Upload a file to the S3 bucket.
  2. Upload a modified version of the same file.
  3. Restore the original version using the S3 console or CLI.
- **Expected Result**: The original version is restored successfully.

#### Test Case 8: Test Backup and Restore

- **Objective**: Ensure that backups are correctly created and can be restored.
- **Steps**:
  1. Create a backup of the application server's data.
  2. Delete the data on the application server.
  3. Restore the data from the backup.
- **Expected Result**: Data is restored successfully without loss.

### 5.4 Performance Testing

#### Test Case 9: Load Testing

- **Objective**: Ensure that the environment can handle expected traffic loads.
- **Steps**:
  1. Simulate concurrent user access to the web server using load testing tools.
  2. Monitor the performance metrics (CPU, memory, network usage).
- **Expected Result**: The environment maintains performance without significant degradation.

#### Test Case 10: Stress Testing

- **Objective**: Determine the maximum load the environment can handle before failure.
- **Steps**:
  1. Gradually increase the load on the web and application servers.
  2. Monitor for any failures or performance bottlenecks.
- **Expected Result**: The environment fails gracefully, with clear indications of the performance limits.


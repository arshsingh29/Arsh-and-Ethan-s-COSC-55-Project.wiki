# TechSavvy Solutions Instances Set Up
## Step 1
Set up the VPC. Make sure there are two subnets, private and public in the region that we are using
 
<img width="1433" alt="Screenshot 2024-08-23 at 12 02 44 AM" src="https://github.com/user-attachments/assets/7c9eca7c-529d-44c9-8df7-7d49b04247cc">

## Step 2
Update the route tree for the VPC by ensuring the public and private routes look as follows:

<img width="1392" alt="Screenshot 2024-08-23 at 12 07 10 AM" src="https://github.com/user-attachments/assets/bd7003c2-6ef8-4167-84a9-ab23fac9f7b5">
<img width="1440" alt="Screenshot 2024-08-25 at 1 00 49 AM" src="https://github.com/user-attachments/assets/2ffa30b6-fc7d-433a-ae26-327bb2d524c5">

## Step 3
Create three AWS Linux instances: Web Server, Bastion Host, and the Application Server. All instances should be created in the created VPC. The Web Server and Bastion Hosts should be created using the public subnet, while the Application Server is internal so it should be created using the private subnet.

<img width="1155" alt="Screenshot 2024-08-25 at 12 48 45 AM" src="https://github.com/user-attachments/assets/bc50b777-36c4-4316-a276-8113bfddde3e">

## Step 4
Update the inbound security group for the Web server. Allow traffic anywhere for HTTP, HTTPS, and SSH. 

<img width="1440" alt="Screenshot 2024-08-25 at 12 52 05 AM" src="https://github.com/user-attachments/assets/48f1d380-f297-406b-9ed0-4508bfa80914">

## Step 5
Update the outbound security for the Bastion Host. This serves as communication point for the internal servers. Allow outbound traffic to SSH using the private IP of the internal servers connected to the VPC. Allow outbound ICMP traffic from the internal server's security group.

<img width="1435" alt="Screenshot 2024-08-25 at 12 57 28 AM" src="https://github.com/user-attachments/assets/b62b46eb-4744-4c1c-ab31-0eb162c079b6">

## Step 6
Update the inbound security group of the Application Server. Allow ICMP traffic from the Bastion Host security group. Allow SSH and TCP traffic from anywhere.

<img width="1439" alt="Screenshot 2024-08-25 at 12 58 34 AM" src="https://github.com/user-attachments/assets/1fbc5585-602f-477a-a996-0f4ec296f55c">

## Step 7
Create an S3 bucket for the primary data storage for the organization

<img width="1440" alt="Screenshot 2024-08-23 at 5 20 53 PM" src="https://github.com/user-attachments/assets/ca6523c0-55ed-46c8-af37-389b3067e708">

## Step 8
Create a backup S3 bucket for data storage

<img width="1435" alt="Screenshot 2024-08-23 at 5 22 15 PM" src="https://github.com/user-attachments/assets/22b3b364-1d04-4e22-b92b-1d280a20ee25">

# Test out the Instances and Systems for usage

## Step 1
SSH into the Web server using the public IP for the instance and then install httpd using `sudo yum instal httpd`. 

<img width="760" alt="Screenshot 2024-08-23 at 10 53 41 PM" src="https://github.com/user-attachments/assets/6acffee2-1deb-476a-ab2b-73e9e0e9a1be">

## Step 2
Using a browser, confirm that the web server is running by entering the IP address in the browser. you should receive a message confirming that it is working. 

<img width="1142" alt="Screenshot 2024-08-23 at 10 59 55 PM" src="https://github.com/user-attachments/assets/eacc9a70-b2d1-41f5-b2d0-381bee7d0cfa">

## Step 3
Confirm that the Application Server is running by first copying your local .pem key into the Bastion Host by using `scp -i /pemfile/path.pem /pemfile/path.pem ec2-user@bastionhostIP`. Then SSH into the Host. Once in the host, SSH into the Application Server. Make sure it is running and that it can also only be accessed using your private key. 

<img width="775" alt="Screenshot 2024-08-24 at 10 17 26 PM" src="https://github.com/user-attachments/assets/e3222719-d753-4d65-b026-5d7e40c1d1a6">

# What's next?
We hope to create a more comprehensive organization in module 4 by utilizing our S3 buckets and our database. We will also look into roles and access control using IAM and how we can implement them into our project. Lastly, we will clean up the site.

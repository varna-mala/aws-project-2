# AWS Project 2 - EC2 Instance Launch and Configuration

## Project Overview
This project demonstrates the launch and basic configuration of an Amazon EC2 instance using the AWS Management Console. The main goal is to understand the process of creating a cloud server, configuring security, and accessing it.

## Objectives
- Launch an EC2 instance.
- Configure security groups (allow HTTP/SSH access).
- Connect to the instance using SSH.
- Verify the web server or application is running.

## Tools & Services Used
- AWS Management Console
- EC2 (Elastic Compute Cloud)
- Security Groups
- SSH (for connecting to the instance)
- Browser (for testing web server)

## Steps Performed
1. Logged in to AWS Management Console.
2. Navigated to **EC2 Dashboard**.
3. Launched a new instance with:
   - Amazon Linux 2 AMI
   - t2.micro instance type
   - Default VPC and subnet
4. Created or assigned a **key pair** for SSH access.
5. Configured **Security Group**:
   - Allowed SSH (port 22) from my IP
   - Allowed HTTP (port 80) from anywhere
6. Started the EC2 instance and noted its **public IP address**.
7. Connected to the instance via SSH:
   ```bash
   ssh -i "my-key.pem" ec2-user@<YOUR_PUBLIC_IP>

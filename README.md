# AWS EC2 Nginx Web Server Setup

This project demonstrates how to deploy and configure a secure Linux web server on AWS cloud infrastructure.

## Technologies Used
* **Cloud Provider:** AWS (EC2, IAM, Security Groups)
* **OS:** Ubuntu Linux
* **Web Server:** Nginx

## Architecture & Configuration Details
1. **EC2 Instance:** Launched a `t2.micro` Ubuntu instance.
2. **Security Group Rules:**
   * **Port 22 (SSH):** Restricted to specific administrative access.
   * **Port 80 (HTTP):** Opened to `0.0.0.0/0` to allow public web traffic.
3. **Web Server Deployment:** Updated the system packages and installed Nginx using `apt`.
4. **Service Management:** Configured Nginx to start automatically on system boot using `systemctl`.

## Proof of Concept
*Note: The active EC2 instance has been terminated to optimize cloud costs. Below is the verification of the successful deployment on the original Public IP (54.145.51.195).*

<img width="1913" height="965" alt="Nginx Web Server Setup Proof" src="https://github.com/user-attachments/assets/b9c350d9-7fef-43d5-9be7-93f9358ba6fb" />

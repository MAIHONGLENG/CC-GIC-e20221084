# AWS EC2 Lab 1 – Launch and Configure a Web Server

## 1. Introduction

This lab demonstrates how to launch an Amazon EC2 instance, connect to it using SSH, install the Apache HTTP Server, and host a simple web page.

## 2. Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Amazon Linux 2023
- Apache HTTP Server (httpd)
- SSH
- Visual Studio Code

## 3. Implementation Steps

### Step 1: Configure Security Group
Configure the security group to allow the required inbound traffic.

![Security Group](images/01-security-group.png)

### Step 2: Create Key Pair
Select the key pair required for securely connecting to the EC2 instance.

![Key Pair](images/02-key-pair.png)

### Step 3: Launch EC2 Instance
Launch an EC2 instance using Amazon Linux 2023.

![Instance Running](images/03-instance-running.png)

### Step 4: Test Web Browser
Access the EC2 instance using its public IPv4 address.

![Browser Test](images/04-browser-test.png)

### Step 5: Connect Through SSH
Connect to the Linux instance using AWS EC2 Instance Connect.

![SSH Connection](images/05-ssh-connection.png)

## 4. Apache Web Server Configuration

Install Apache:

`sudo dnf install -y httpd`

Start Apache:

`sudo systemctl start httpd`

Enable Apache at system startup:

`sudo systemctl enable httpd`

Check Apache status:

`sudo systemctl status httpd`

## 5. Create a Test Web Page

Create a simple HTML page:

`echo "Hello World from Educative($(hostname))" | sudo tee /var/www/html/index.html`

Open the instance's public IPv4 address in a web browser to verify the web server.

## 6. Conclusion

In this lab, I successfully launched an Amazon EC2 instance using Amazon Linux 2023. I configured the security group, created a key pair, and connected to the instance through SSH. I installed and configured the Apache HTTP Server, created a simple Hello World web page, and verified that it was accessible through the public IPv4 address. Finally, I terminated the EC2 instance to complete the cleanup process.

This lab helped me understand the basic process of deploying and hosting a web server using AWS EC2.
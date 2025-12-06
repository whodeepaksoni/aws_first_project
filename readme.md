🟦 AWS Multi-Tier Project (EC2 + RDS + AMI + PHP Form Submission)

This project demonstrates a multi-tier architecture on AWS using:

EC2 (Web Tier) – PHP Form Application

AMI – Pre-configured image to auto-launch servers

RDS MySQL – Stores form submission data

Security Groups – Properly restricted communication between tiers

HTML/PHP Form – Sends data to backend API

MySQL Table – Stores firstname + email

🚀 Project Architecture
Tier-1: Web Tier (EC2)

Apache installed

PHP installed

PHP code for firstname & email submission

Sends data to RDS

EC2 was manually configured once, then an AMI was created

Auto Scaling Group uses the AMI (optional)

Tier-2: Database Tier (RDS MySQL)

MySQL DB instance (port 3306)

Public access: No

Accessible only from EC2 Security Group

Database details:

DB Name: database-1
Table Name: database-1

📦 Tech Stack Used
Component	Service
Compute	EC2 + AMI
Database	Amazon RDS (MySQL)
Backend	PHP
Web Server	Apache
Connectivity	Security Groups
OS	Ubuntu
📁 Project Folder Structure
/project
│── index.php
│── read.php (for viewing DB records - optional)
│── readme.md
│── project-images

🛠️ Steps Performed in This Project
1️⃣ Created EC2 + Installed Required Packages
sudo apt update
sudo apt install apache2 -y
sudo apt install php php-mysqli -y

2️⃣ Placed PHP & HTML Files in Web Directory
/var/www/html/index.html
/var/www/html/index.php

3️⃣ Created RDS MySQL Database

MySQL shell me:

CREATE DATABASE mydb;
USE mydb;

CREATE TABLE data (
  id INT AUTO_INCREMENT PRIMARY KEY,
  firstname VARCHAR(100),
  email VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

🧪 Testing the Application
1. Open EC2 public IP
http://<EC2-Public-IP>/

2. Form Fill & Submit

firstname

email

3. Data Stored in RDS MySQL

Verify data:

SELECT * FROM data;

🎯 AMI Creation

After complete configuration:

Go to EC2

Select instance

Actions → Image → Create Image (AMI)

Use this AMI for:

Auto Scaling Group

Multiple server deployments

🔐 Security Group Flow
Source	Destination	Port
Internet	EC2	80
Your IP	EC2	22
EC2 SG	RDS SG	3306
⭐ Features

No need to reconfigure new EC2 instances

AMI auto-installs Apache, PHP, project code

Secure RDS connection

Clear and simple PHP-based backend

Multi-tier architecture following AWS best practices

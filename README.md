Project - 1
Elastic Beanstalk Deployment with RDS Integration
Overview
This project demonstrates how to deploy an application using AWS Elastic Beanstalk with an RDS MySQL database backend. The setup also verifies connectivity between the EC2 instance and the RDS database using a test script.
🏗 Architecture Diagram
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f898f697-6bc1-4d28-bbdb-85ec58a7b031" />

Step-by-Step Setup Guide
1.
Create RDS Database
o
Launch an RDS MySQL instance in AWS.
o
Note the endpoint, username, and password.
2.
Deploy Elastic Beanstalk Application
o
Create a new Elastic Beanstalk environment.
o
Configure it to connect to the RDS instance (via environment variables).
3.
Connect EC2 to RDS
o
SSH into the EC2 instance:
o
ssh -i mykey.pem ubuntu@<EC2_PUBLIC_IP>
o
Install MySQL client:
o
sudo apt update && sudo apt install -y mysql-client
o
Test connection:
o
mysql -h <RDS_ENDPOINT> -u <DB_USER> -p
4.
Run Test Script
o
Upload db_test.sh to EC2.
o
Run:
o
chmod +x db_test.sh
o
./db_test.sh
Security Considerations
•
Do not hardcode DB passwords in scripts. Use:
o
~/.my.cnf file with chmod 600 permissions.
o
Or AWS Secrets Manager for production.
•
Restrict RDS Security Group to allow access only from the EC2 instance SG.
•
Enable encryption at rest (RDS KMS) and in transit (SSL).
Commands to Access RDS from EC2
# Install MySQL client on EC2 (if not already installed)
sudo apt update
sudo apt install -y mysql-client
# Connect to RDS from EC2
mysql -h <RDS_ENDPOINT> -u <DB_USER> -p
# Example: Select the database
USE mydatabase;
# Example: Run a simple query
SELECT * FROM mytable;
Test Script for Database Operations (db_test.sh)
#!/bin/bash
# Simple script to test RDS connection from EC2
# Load credentials from ~/.my.cnf (safer option, no password warnings)
mysql -e "CREATE DATABASE IF NOT EXISTS testdb;"
mysql -e "USE testdb; CREATE TABLE IF NOT EXISTS messages (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(255));"
mysql -e "USE testdb; INSERT INTO messages (name) VALUES ('Hello from Ubuntu EC2');"
mysql -e "USE testdb; SELECT * FROM messages;"
Make executable:
chmod +x db_test.sh
./db_test.sh
Screenshots & Output Examples
Elastic Beanstalk
<img width="1432" height="805" alt="image" src="https://github.com/user-attachments/assets/1983b238-8c2b-492f-9d5a-e3bd2cfd731e" />

Relational Database
<img width="1432" height="805" alt="image" src="https://github.com/user-attachments/assets/8e0d85ad-f8b2-4b58-b307-efb894a6a9d7" />

RDS Connection Test
mysql -h mydb.xxxxxx.us-east-1.rds.amazonaws.com -u admin -p
Script Output (db_test.sh)
<img width="1299" height="415" alt="image" src="https://github.com/user-attachments/assets/abec1b2c-2c38-49cf-a81f-046f0201984f" />

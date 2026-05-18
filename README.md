## Project - 1 ##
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


## Project – 2 ##
EC2 Instance Launch with Enforced Tagging Policy
Objective
Enforce mandatory tags on every EC2 instance at launch to improve identification, accountability, and cost management. The policy must:
Require tags: Name, emailID, phoneNo, Place Name = <YourName>
emailID = your.email@example.com
phoneNo = <yourPhoneNumber>
Place = Pune
Primary: Identity
-based IAM policy that denies ec2:RunInstances if required tags are missing, empty, or Place != Pune. The Deny is scoped to EC2 instances to avoid side effects on other resources created during RunInstances (ENI, volumes, security groups).
Enforce Place = Pune
Prevent instance creation when tags are missing/invalid
Required Tags
Name = <YourName>
emailID = your.email@example.com
phoneNo = <yourPhoneNumber>
Place = Pune
Enforcement Approach
Primary: Identity-based IAM policy that denies ec2:RunInstances if required tags are missing, empty, or Place != Pune. The Deny is scoped to EC2 instances to avoid side effects on other resources created during RunInstances (ENI, volumes, security groups).
IAM Policy (instance
-only enforcement)
This policy enforces tags for the EC2 instance resource at launch.
<img width="477" height="599" alt="image" src="https://github.com/user-attachments/assets/cc81e1de-c480-4faf-8a85-7c6e2587ab6c" />

Note: An explicit Deny overrides any Allow (including AdministratorAccess).
Launch with all required tags (success case).
Launch without tags (failure).
Launch with Place ≠ Pune (failure).
Decode the authorization failure message to confirm the specific Deny Sid.
Test Procedure
Results (attach screenshots)
1. IAM policy creation/attachment to user
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b0ff6102-a934-48c8-a485-77122885d50a" />

2. EC2 console: Instance launched successfully with tags
   <img width="1908" height="903" alt="image" src="https://github.com/user-attachments/assets/46cf4519-0f2f-4e0e-b7b7-b8d9f15fecdb" />

4.  EC2 console: Launch failed without tags (authorization error)
   <img width="1919" height="905" alt="image" src="https://github.com/user-attachments/assets/8c8f5e2c-46b4-4f74-87a2-7bc11185621a" />

Observed behavior:
Success when all four tags present and Place=Pune.
Failure when any tag missing or empty.
Failure when Place ≠ Pune.
Initial failures referenced network
-interface/security-group because ec2:RunInstances is evaluated against all created resources. Scoping the IAM Deny to instance/* fixed unintended denials.
Reasoning
ec2:RunInstances creates multiple resources (instance, ENI, EBS). IAM evaluates conditions per affected
resource. If Deny uses Resource "*" and checks aws:RequestTag/…, the condition may match for ENIs or security groups (which don’t receive those request tags), causing a denial.
By scoping Resource to arn:aws:ec2:
::instance/*, we enforce tagging strictly on the instance while avoiding false denials on related resources.
Tag Policies (Organizations) provide console validation and reporting; IAM/SCP provides hard enforcement
across Console/CLI/SDK.
STEP
-BY-STEP GUIDE
Apply tags while launching EC2
•
Console: EC2 > Instances > Launch instances.
•
Configure AMI, instance type, key pair, network.
•
Step “Add tags”: Add four tags exactly: Name, emailID, phoneNo, Place=Pune.
•
If you enforce only instance tags, set “Resource types to tag” = Instance.
•
If you enforce tags on ENI/Volume too, choose “Tag all resources.”
•
Launch and verify the instance shows the tags under Tags tab.
•
Enforce the tag policy
•
Identity-based IAM policy (single account; hard enforcement): Console: IAM > Policies > Create policy > JSON > paste the “IAM Policy (instance-only)” JSON.
•
Name: Deny-RunInstances-Required-Tags.
•
Save, then attach to the IAM user/role that launches instances.

## Project – 3 ##
3-Tier Infrastructure Deployment Using Terraform Modules
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f637a932-f74d-421b-9eff-55626d2a731f" />

The stack includes:
•
Networking: Custom VPC with 2 AZs, public/private subnets, IGW, NAT GW, route tables, SGs
•
Web tier (public): EC2 with Nginx serving a registration form
•
App tier (private): EC2 running PHP to process form and write to DB
•
DB tier (private): RDS (MySQL/PostgreSQL) reachable only from the app tier
Prerequisites
•
AWS
•
An AWS account with permissions to create VPC, EC2, IAM key pairs, RDS, Elastic IPs, and related networking
•
AWS CLI v2 configured (aws configure)
•
Tools
•
Terraform >= 1.4 (1.6+ recommended)
•
OpenSSH client (ssh, scp)
•
Optional: Ansible >= 2.13 if you choose the Ansible provisioning path
•
SSH key pair
•
Generate a key and import it to AWS as a Key Pair:
•
ssh-keygen -t rsa -b 4096 -f ~/.ssh/three-tier -N ""
•
aws ec2 import-key-pair --key-name three-tier-key --public-key-material fileb://~/.ssh/three-tier.pub
•
Costs
•
This deployment creates a NAT Gateway and an RDS instance, which incur hourly charges. Use a sandbox account and destroy when done.
•
Repo layout (typical)
•
modules/vpc
•
modules/ec2
•
modules/rds
•
envs/dev/main.tf, variables.tf, outputs.tf
•
provisioners/ (scripts/templates used by remote-exec or Ansible)
•
Variables (example you will set in terraform.tfvars)
•
project_name, region, azs
•
vpc_cidr, public_subnet_cidrs, private_subnet_cidrs
•
ssh_key_name (e.g., three-tier-key), allow_ssh_cidr (your_ip/32)
•
db_engine (mysql|postgres), db_instance_class, db_username, db_password, db_allocated_storage
•
instance types for web/app (e.g., t3.micro)
•
Optional flags: multi_az for RDS, enable_nat_gateway (must be true to meet requirements)
Steps to deploy
1.
Prepare variables
•
Create envs/dev/terraform.tfvars with values appropriate for your region:
project_name = "three-tier-demo" region = "us-east-1" azs = ["us-east-1a", "us-east-1b"]
vpc_cidr = "10.0.0.0/16" public_subnet_cidrs = ["10.0.1.0/24", "10.0.2.0/24"] private_subnet_cidrs = ["10.0.11.0/24", "10.0.12.0/24"]
ssh_key_name = "three-tier-key" allow_ssh_cidr = "YOUR.PUBLIC.IP.ADDR/32" # for SSH to the web instance (bastion)
web_instance_type = "t3.micro" app_instance_type = "t3.micro"
db_engine = "mysql" db_engine_version = "8.0.36" db_instance_class = "db.t3.micro"
db_username = "appuser" db_allocated_storage = 20
•
Pass your DB password securely (don’t commit it): export TF_VAR_db_password='ChangeMe-Strong-Password!'
2.
Initialize and plan
•
cd envs/dev
•
terraform init
•
terraform validate
•
terraform plan
3.
Apply
•
terraform apply
•
Confirm with yes. Provisioning takes ~10–20 minutes (RDS + NAT).
•
Outputs will include:
•
web_public_ip / web_public_dns
•
app_private_ip
•
rds_endpoint
•
vpc_id, subnet IDs, security group IDs
4.
What Terraform creates (using modules)
•
VPC module:
•
VPC, 2 public and 2 private subnets (across 2 AZs)
•
Internet Gateway attached to the VPC
•
NAT Gateway in a public subnet with EIP
•
Route tables: public subnets -> IGW; private subnets -> NAT GW
•
Optional: Network ACLs (default allow)
•
EC2 module (web, public):
•
Amazon Linux 2023
•
Security Group: inbound 80 from 0.0.0.0/0; optional 22 from allow_ssh_cidr
•
user_data + remote-exec to:
•
install Nginx
•
deploy index.html with a registration form (POST to /submit.php)
•
configure Nginx reverse proxy for /submit.php to the app server (private IP)
•
EC2 module (app, private):
•
Amazon Linux 2023
•
Security Group: inbound 80 from web SG only
•
Remote provisioning via SSH through the web instance (bastion_host) to:
•
install httpd (Apache), php, php-mysqli (or php-pgsql for PostgreSQL)
•
place submit.php in /var/www/html/submit.php
•
create a config file with RDS endpoint/credentials (lab only; use Secrets Manager in production)
•
RDS module:
•
RDS instance (MySQL or PostgreSQL) in private subnets (DB subnet group)
•
Security Group: allows DB port only from the app SG
•
Public accessibility disabled
5.
Test the app
•
In a browser, open http://<web_public_dns> (from outputs).
•
Fill and submit the registration form; you should receive a success response from the app tier.
•
Optional DB check (from app instance):
•
SSH to web instance: ssh -i ~/.ssh/three-tier ec2-user@<web_public_ip>
•
From web, SSH to app: ssh ec2-user@<app_private_ip>
•
Install mysql client if needed: sudo dnf install -y mysql
•
Connect: mysql -h <rds_endpoint> -u appuser -p
•
Verify inserted rows in your table (e.g., registrations).
6.
Optional: Ansible provisioning path
•
If you prefer Ansible for package install and file deployment:
•
Terraform still builds networking, EC2, and RDS.
•
Use local-exec to run ansible-playbook post-provision, or run Ansible manually using the web instance as a bastion:
•
Inventory example: [web] web ansible_host=<web_public_ip> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/three-tier
[app] app ansible_host=<app_private_ip> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/three-tier ansible_ssh_common_args='-o ProxyCommand="ssh -i ~/.ssh/three-tier -W %h:%p ec2-user@<web_public_ip>"'
•
Playbooks:
•
web.yml: install nginx, deploy index.html, configure reverse proxy to app
•
app.yml: install httpd/php, deploy submit.php, configure DB connection
•
Then:
•
ansible-playbook -i inventories/dev/hosts.ini playbooks/web.yml
•
ansible-playbook -i inventories/dev/hosts.ini playbooks/app.yml
7.
Destroy when done
•
terraform destroy
•
Confirm with yes. This removes the NAT GW and RDS to stop costs.
How the system works
•
Network topology
•
A custom VPC spans two AZs with:
•
Public subnets: route 0.0.0.0/0 to the Internet Gateway
•
Private subnets: route 0.0.0.0/0 to the NAT Gateway for outbound-only internet access
•
Security is enforced primarily with Security Groups:
•
Web SG: inbound 80/tcp from anywhere; optional 22/tcp from your IP
•
App SG: inbound 80/tcp only from Web SG
•
DB SG: inbound 3306/tcp (MySQL) or 5432/tcp (PostgreSQL) only from App SG
•
NACLs remain default/allow for this lab (you can harden if needed)
•
Web tier (public EC2 with Nginx)
•
Serves a static registration form at /
•
The form submits to /submit.php on the same host
•
Nginx reverse-proxies /submit.php to the private app instance over the VPC using the app’s private IP
•
This ensures end users never reach private networks directly
•
Application tier (private EC2 with PHP)
•
Runs Apache + PHP to process POST /submit.php
•
Reads form fields (e.g., name, email, phone, place), validates input, and connects to the DB using the RDS endpoint
•
Inserts the registration data into a table (created on first run or via a bootstrap script)
•
The instance has no public IP; inbound is allowed only from the web SG; outbound goes through the NAT for updates
•
Database tier (Amazon RDS)
•
Deployed in private subnets via a DB subnet group (spanning two AZs)
•
Not publicly accessible; accepts connections only from the app SG
•
Stores registration records; optional backups, Multi-AZ, and automatic minor version upgrades can be enabled via variables
•
Provisioning and automation
•
Terraform modules separate concerns:
•
vpc module: all networking components
•
ec2 module: parameterized EC2 creation for both web and app roles
•
rds module: DB instance + subnet group + SG
•
Configuration automation:
•
Default approach uses Terraform remote-exec to install packages and drop config files
•
For the private app instance, remote-exec connects via the web instance as a bastion
•
Optional Ansible playbooks can be run via local-exec or after apply, using the same bastion pattern
•
Secrets note: In this lab, DB credentials may be provisioned via variables/user_data for simplicity. In production, store secrets in AWS Secrets Manager or SSM Parameter Store and fetch them at runtime.
•
Data flow
1.
Browser -> Web (HTTP 80)
2.
Web Nginx reverse-proxy -> App (HTTP 80 over private IP)
3.
App PHP -> RDS (DB port over private IP)
4.
RDS -> persistent storage; App returns success; Web forwards response to the browser
•
Observability and access
•
You can SSH to the web instance using your key from your IP
•
From web, you can hop into the app instance (private) for troubleshooting
•
Logs:
•
Web: /var/log/nginx
•
App: /var/log/httpd (or php-fpm if used)
•
CloudWatch integration can be added as an enhancement (not required for the lab)
Screenshots:
Registration Form:
<img width="1429" height="804" alt="image" src="https://github.com/user-attachments/assets/7920372e-3062-47b1-bd6a-8ee19a019a96" />

Submit-form
<img width="1650" height="928" alt="image" src="https://github.com/user-attachments/assets/771e6133-cefc-485c-b9b0-efcbf6fda738" />

Github Link: https://github.com/Aniket2699/Terraform-AWS-3-Tier.git

## Project - 4 ##
ECR Image Push Automation with Lambda, DynamoDB, SNS, and S3
This project automates the process of handling Docker image pushes to Amazon ECR using AWS EventBridge and AWS Lambda. When a new image is pushed, it automatically:
1.
Logs metadata to DynamoDB
2.
Sends a notification via SNS
3.
Stores a JSON metadata file in S3
1. Architecture Diagram
Below is the high-level architecture:
<img width="1536" height="599" alt="image" src="https://github.com/user-attachments/assets/93310ab7-1e04-4e2d-95eb-4ab6dbfffc9f" />

2. Deployment Steps
Step 1: Prerequisites
•
AWS Account
•
Jenkins server with:
o
Docker installed
o
AWS CLI installed and configured
•
IAM roles with required permissions for:
o
ECR
o
Lambda
o
DynamoDB
o
SNS
o
S3
o
EventBridge
Step 2: Create AWS Resources
a) Create ECR Repository
aws ecr create-repository --repository-name my-node-app
b) Create DynamoDB Table
•
Table Name: ECRImageLogs
•
Primary Key: ImageTag (String)
c) Create S3 Bucket
aws s3 mb s3://ecr-image-metadata-<account-id>
Step 3: Configure SNS Topic
1.
Create SNS topic:
2.
aws sns create-topic --name ECRImagePushTopic
3.
Subscribe your email:
4.
aws sns subscribe \
5.
--topic-arn arn:aws:sns:us-east-1:<account-id>:ECRImagePushTopic \
6.
--protocol email \
7.
--notification-endpoint your-email@example.com
8.
Confirm the subscription from your email.
Step 4: Create Lambda Function
•
Runtime: Node.js 18.x or 20.x
•
Handler: index.handler
•
Attach a role with permissions:
o
DynamoDB full access
o
SNS publish
o
S3 write
o
CloudWatch logs
Lambda Code:
Refer to my github
Step 5: Configure EventBridge
•
Create a rule that triggers on ECR Image Push events:
o
Source: aws.ecr
o
Detail-Type: ECR Image Action
•
Target: Lambda function created above.
Step 6: Jenkins Pipeline
The file is on GitHub
3. Explanation of Each Component
Component
Purpose
Jenkins
Automates building and pushing Docker images to Amazon ECR.
Amazon ECR
Stores the Docker images.
Amazon EventBridge
Detects new image push events in ECR and triggers the Lambda function.
AWS Lambda
Executes serverless logic to update DynamoDB, send SNS alerts, and update S3.
DynamoDB
Maintains a record of all images pushed with timestamps.
SNS
Sends notifications whenever a new image is pushed.
Component
Purpose
S3
Stores JSON metadata files for historical and auditing purposes.
Sample Outputs
DynamoDB Table Record
<img width="1431" height="676" alt="image" src="https://github.com/user-attachments/assets/22a781ad-88e4-497f-9df5-21f9e4da32a8" />
S3 Metadata JSON
File Path: metadata/my-node-app-12.json
<img width="1431" height="651" alt="image" src="https://github.com/user-attachments/assets/f98eee87-d6c9-4b2c-9176-b10c8d2d5172" />

SNS Email-json Notification
<img width="620" height="742" alt="image" src="https://github.com/user-attachments/assets/7676eeeb-c0f0-4846-9162-d4974a01fe0c" />

Github - Repo Link :
https://github.com/Aniket2699/automated-docker-ecr-deployment.git

## Project – 5 ##
Flask-Based Student Registration Web Application
Project Overview
This project is a Flask-based Student Registration System that allows users to:
•
Register students via a web form.
•
Store student information securely in a MySQL database.
•
View all registered students in a clean, tabular format.
•
Perform basic CRUD operations (Create, Read, Update, Delete).
The project is designed to help you gain hands-on experience with:
•
Web development using Flask.
•
Form handling and data validation.
•
Backend database operations.
•
Deployment automation using Jenkins and optionally AWS EC2.
Technology Stack
Layer
Technology
Frontend
HTML, CSS, Bootstrap
Backend
Python (Flask)
Database
MySQL
Version Control
Git, GitHub
CI/CD (Optional)
Jenkins, AWS EC2
Features
•
Student Registration Form: Capture name, email, phone, course, and address.
•
Validation: Client-side and server-side input validation.
•
Persistent Storage: Store and retrieve student data using MySQL.
•
Student List View: Display registered students in a table.
•
🛡 Secure Credentials: Use .env file to store sensitive data.
•
CI/CD Ready: Jenkins pipeline configuration for automated deployment.
Project Structure
stud-reg-flask-app/
├── app.py # Main Flask application
├── config.py # Configuration for database & Flask
├── schema.sql # MySQL database schema
├── requirements.txt # Python dependencies
├── templates/
│ ├── base.html # Base template for reusability
│ ├── register.html # Registration form page
│ └── students.html # Display registered students
├── static/
│ └── css/
│ └── styles.css # Custom styling
├── .env # Environment variables (not pushed to GitHub)
├── .gitignore # Files to be ignored in version control
└── README.md # Project documentation
Setup Instructions
1. Clone the Repository
git clone https://github.com/<your-username>/stud-reg-flask-app.git
cd stud-reg-flask-app
2. Create Virtual Environment
python -m venv venv
source venv/bin/activate # For Linux/Mac
venv\Scripts\activate # For Windows
3. Install Dependencies
pip install -r requirements.txt
4. Configure .env File
Create a .env file in the project root:
FLASK_ENV=development
SECRET_KEY=your_secret_key_here
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=student_db
DB_PORT=3306
Important: Never commit .env to GitHub. It contains sensitive credentials.
5. Initialize the Database
Run the schema.sql file to create the database and table:
mysql -u root -p < schema.sql
6. Run the Flask Application
python app.py
Visit the application in your browser: http://127.0.0.1:5000
•
http://127.0.0.1:5000/register → Student registration form
•
http://127.0.0.1:5000/students → View registered students

Screenshots
Home / Registration Form
<img width="1917" height="972" alt="image" src="https://github.com/user-attachments/assets/e03bf71e-e879-440f-9aaa-793f958c8ef9" />

View Registered Students
<img width="1916" height="967" alt="image" src="https://github.com/user-attachments/assets/fde1c196-0cde-49dd-b797-1d4e16dc3a3e" />

Explanation of Major Components
1. app.py
•
The core Flask application.
•
Contains routes for:
o
/register → Student registration page.
o
/students → Display all registered students.
•
Handles database interactions and validations.
2. config.py
•
Loads environment variables using python-dotenv.
•
Stores secure database configuration and secret key settings.
3. templates/
•
base.html → Common layout template for reusability.
•
register.html → Student registration form page.
•
students.html → Page to display all students in a tabular format.
4. schema.sql
Defines the structure of the MySQL database and table:
CREATE DATABASE IF NOT EXISTS student_db;
USE student_db;
CREATE TABLE IF NOT EXISTS students (
id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(100) NOT NULL,
email VARCHAR(100) UNIQUE NOT NULL,
phone VARCHAR(15) NOT NULL,
course VARCHAR(50) NOT NULL,
address TEXT NOT NULL,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
5. requirements.txt
Python dependencies required for the project:
Flask
mysql-connector-python
python-dotenv
Optional: Jenkins Deployment
1.
Create a Jenkinsfile for pipeline automation:
o
Pull latest code from GitHub.
o
Install dependencies.
o
Run tests (optional).
o
Deploy to an AWS EC2 instance.
2.
Configure Jenkins:
o
Add GitHub webhook for auto-build.
o
Use credentials manager for .env and secrets.
Github Link : https://github.com/Aniket2699/Student-Registeration_flask-app.git

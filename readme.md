 #  **SET-UP AWS BACKUP PLAN FOR EC2 AND RDS** 
## Project Objective

The objective of this project is to implement a centralized backup and recovery solution using AWS Backup for Amazon EC2 and Amazon RDS resources.
This project demonstrates how organizations protect critical infrastructure and databases against accidental deletion, system failures, ransomware attacks, and disaster recovery scenarios.## Project Architecture
 ```bash             
                    AWS Backup
                         |
        ----------------------------------
        |                                |
        |                                |
   Amazon EC2                      Amazon RDS
 (Apache Web Server)            (MySQL Database)
        |                                |
        |                                |
   Test Files                     Student Records

```
---

## Prerequisites
**Before starting this project, ensure the following:**

* AWS Account
* IAM User with Administrator Access
* EC2 Key Pair
* Basic Linux Knowledge
* Internet Connection
---

## AWS Services Used

|Service	| Purpose |
|:---- | :---- |
Amazon EC2	| Host sample web application
Amazon RDS |	Host MySQL database
AWS Backup|	Centralized backup management
IAM |	Access management
VPC |	Network configuration
Security Groups |	Network security
---

# **Step 1: Launch EC2 Instance**
**Create EC2 Instance**
Navigate to:

```bash
AWS Console → EC2 → Launch Instance
```
**Configuration**
|Parameter|	Value|
| :---- | :----|
Name |	Backup-Project-EC2
AMI | Ubuntu 24.04 LTS
Instance Type |	t2.micro
Key Pair |	Existing/New
Security Group |	SSH (22), HTTP (80)

Click Launch Instance.
![01](./imgs/Screenshot%202026-06-13%20133950.png)

----

# **Step 2: Connect to EC2**
Connect using SSH:
ssh -i project.pem ubuntu@ < EC2-Public-IP >
Verify connection.
![02](./imgs/Screenshot%202026-06-13%20134151.png)

---

# **Step 3: Install Apache Web Server**
Update packages:
```bash
sudo apt update
```
Install Apache:
```bash
sudo apt install apache2 -y
```
Check status:
```bash
sudo systemctl status apache2
```
Enable service:
```bash
sudo systemctl enable apache2
```
![03](./imgs/Screenshot%202026-06-13%20134647.png)
![04](./imgs/Screenshot%202026-06-13%20134730.png)


---

# **Step 4: Create Sample Data**
Create a sample webpage:
```bash
echo "<h1>AWS Backup Project</h1>" | sudo tee /var/www/html/index.html

Open browser:

http://<EC2-Public-IP>

Output:

AWS Backup Project
```
![05](./imgs/Screenshot%202026-06-13%20134928.png)

-----
# **Step 5: Create Additional Files**

Create sample business data:
```bash
mkdir backup-data

cd backup-data

Create file:

echo "Important Project File" > project.txt

Verify:

cat project.txt

Output:

Important Project File
```
![06](./imgs/Screenshot%202026-06-13%20135101.png)

----

# **Step 6: Create Amazon RDS Database**

Navigate to:

```bash 
AWS Console → RDS → Create Database
```
Configuration
---
|Parameter|	Value
|:--- | :---- |
Engine	|MySQL
Template |	Free Tier
DB Identifier |	backup-project
Username |	admin
Instance Class |	db.t3.micro
Storage |	20 GB GP3|

**Connectivity**
* Select the same VPC as EC2.
* Create a DB Subnet Group with subnets from multiple Availability Zones.
* Enable Public Access (for testing).
* Allow MySQL traffic on port 3306.

Create the database and wait until the status changes to Available.
 ![07](./imgs/Screenshot%202026-06-13%20140010.png)
 ![08](./imgs/Screenshot%202026-06-13%20141832.png)
___

 # **Step 7: Connect to Database**

```bash
Install MySQL Client:

sudo apt install mysql-client -y

Connect:

mysql -h <RDS-ENDPOINT> -u admin -p
```

![09](./imgs/Screenshot%202026-06-13%20141948.png)

----

# **Step 8: Create Database and Table**

```bash
Create database:

CREATE DATABASE backupdb;

Select database:

USE backupdb;

Create table:

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

Insert data:

INSERT INTO students(name,email)
VALUES ('Sakshi','sakshi@gmail.com');

Verify:

SELECT * FROM students;
```
![10](./imgs/Screenshot%202026-06-13%20154621.png)

----

# **Step 9: Create Backup Vault**

Navigate to:
```bash
AWS Backup → Backup Vaults
```
Create:
```bash
Vault Name:
project-backup-vault
```
Use default AWS-managed encryption key.

![11](./imgs/Screenshot%202026-06-13%20155005.png)

----

# **Step 10: Create Backup Plan**
```bash
Navigate to:

AWS Backup → Backup Plans → Create Backup Plan

Configuration:

Plan Name:
Daily-Backup-Plan

Rule Name:
DailyBackup

Frequency:
Daily

Retention:
7 Days

Backup Vault:
project-backup-vault

Create the plan.
```
![12](./imgs/Screenshot%202026-06-13%20155307.png)

---

# **Step 11: Assign Resources**

Assign the following resources:
```bash
Amazon EC2 Instance
Amazon RDS Database
```
Create the assignment.
![13](./imgs/Screenshot%202026-06-13%20155852.png)
![14](./imgs/Screenshot%202026-06-13%20155907.png)
___

# **Step 12: Run On-Demand Backup**

Navigate to:

* AWS Backup → Protected Resources

* Create an on-demand backup for:

EC2 Instance
RDS Database
![15](./imgs/Screenshot%202026-06-13%20160248.png)

----

# **Step 13: Verify Backup Jobs**

Navigate to:

* AWS Backup → Backup Jobs

* Verify that all jobs show:

**Completed**

---

# **Step 14: Verify Recovery Points**

Navigate to:

**AWS Backup → Backup Vaults → project-backup-vault**

Verify:

* EC2 Recovery Point
* RDS Recovery Point

![16](./imgs/Screenshot%202026-06-13%20161853.png)

---

# AWS Console Sections Used
### Amazon EC2
* Instances
* Security Groups
* Key Pairs
### Amazon RDS
* Databases
* Connectivity & Security
* DB Subnet Groups
### AWS Backup
* Backup Vaults
* Backup Plans
* Protected Resources
* Backup Jobs
* Recovery Points

---

# **Issues Faced and Resolution**
## **Issue 1: DB Subnet Group Error**

Problem:
The DB subnet group did not meet Availability Zone coverage requirements.

Resolution:
Created a DB Subnet Group using subnets from multiple Availability Zones.

## **Issue 2: RDS Connectivity Timeout**

Problem:
Connection to the RDS endpoint timed out on port 3306.

Resolution:
Updated Security Group inbound rules and verified EC2-to-RDS network connectivity.

## **Issue 3: Unknown Database Error**

Problem:
Received an "Unknown database 'backupdb'" error while creating tables.

Resolution:
Created the database manually and then selected it using the USE backupdb; command before creating tables.

---

# Conclusion

This project provided hands-on experience with AWS Backup, Amazon EC2, and Amazon RDS. A centralized backup strategy was implemented to protect cloud infrastructure and database resources. Automated backups were configured, recovery points were validated, and disaster recovery concepts were explored.
The project enhanced practical knowledge of cloud resource management, backup planning, database administration, VPC networking, and security group configuration. These skills are essential for AWS Cloud Engineer, Cloud Administrator, and DevOps Engineer roles.

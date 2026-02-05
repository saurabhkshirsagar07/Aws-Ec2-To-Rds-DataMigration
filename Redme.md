# Migration of MySQL Database from Amazon Linux EC2 to AWS RDS

## 1. Introduction

 ### In today’s world, it is very important for applications to be scalable, secure, and highly available.
### When MySQL is managed manually on an EC2 instance:

* ### Backups have to be taken manually
* ### High availability is not provided
* ### Maintenance cost is high

 AWS RDS (Relational Database Service) is a fully managed database service.
In this project, a MySQL database running on an Amazon Linux EC2 instance has been migrated to AWS RDS MySQL.
***
## 2. Problem Statement

 ### In the existing setup:

* ### The MySQL database was running on an EC2 instance
* ### Backup, patching, and maintenance had to be done manually
* ### Scalability and availability were limited
***
# * Solution:

* ### Migrate the database to AWS RDS MySQL.
****
## 3.Architecture Overview :
### The migration process involves:
   * A traditional database server.
   * An EC2 instance used as a migration client.
   * AWS RDS as the target managed database service

![](./img/migtation.drawio.png)   

   

## 4. AWS Services Used

### Amazon EC2
   * Amazon Linux OS
   * Used as the source MySQL database
### Amazon RDS (MySQL)
   * Target database
   * Fully managed service
### Amazon VPC
   * Used to keep EC2 and RDS in the same network
### Security Groups
   * Used to allow port 3306 (MySQL)
### IAM (Indirectly)
   * Used to manage access to AWS resources

## 5. Project Methodology 

## Step 1: Launch EC2 & Install MySQL (Traditional Setup)

![](./img/Traditional_DB.png)

    bash

      sudo yum update -y
      sudo yum install mariadb105-server -y
      sudo systemctl start mariadb
      sudo systemctl enable mariadb

![](./img/mariadb105.png)

## Step 2:Login & create database:

    bash 
      sudo mysql -u root -p

    sql

       CREATE DATABASE projectdb;
       SHOW DATABASES;
       USE projectdb;
       CREATE TABLE;
       SHOW TABLES;     

![](./img/project.png)       

## Step 1: Source Database Analysis

  * Verified whether MySQL is running on the EC2 instance.

### Theory:
Before performing migration, it is essential that the source database is stable and accessible.

## Step 2: Database Backup (mysqldump)

     bash

    sudo  mysqldump -u root -p projectdb > project_bkp.sql

![](./img/bkp.png)

### Theory:
The mysqldump tool takes a logical backup of the database, which includes tables, data, and indexes.

## Step 3: RDS MySQL Instance Creation
  * Created an RDS MySQL instance using the AWS Management Console.

### Theory:
 #### RDS automatically:
   * Manages the operating system
   * Handles MySQL patching
   * Provides backup functionality

## Step 4: Network & Security Configuration
   * Opened port 3306 in the RDS Security Group
   * Allowed EC2 → RDS connectivity

### Theory:
A Security Group works like an AWS firewall.

## Step 5: Connectivity Test
   
    bash

      sudo mysql -h rds-endpoint -u admin -p
![](./img/2.png)

### Theory:
Checking connectivity before migration helps avoid failures during the migration process.

## Step 6: Database Restore in RDS
     
    bash
      
      sudo mysql -h rds-endpoint -u admin -p mydatabase < project_bkp.sql

![](./img/1.png)

### Theory:
The database is recreated in RDS using the dump file.

## Step 7: Data Verification
  * Check tables
  * Check record counts
       
        sql

        USE mydatabase;
        SHOW TABLES;
        SELECT COUNT(*) FROM table_name;

![](./img/Screenshot%202025-12-21%20172735.png)   

### Theory:
Verifying data integrity is the most important part of the migration process.
 
## Step 8: Application Configuration Update

* In the application, replaced localhost with the RDS endpoint

###   Theory:
The application now connects directly to RDS.


## 6. Advantages of Using AWS RDS
  * Automatic backups
  * High availability
  * Easy scaling
  * Better security
  * Less operational overhead

## 7. Limitations
   * Slightly higher cost compared to EC2 MySQL
   * Limited OS-level access

## 8. Conclusion 

### In this project, a MySQL database running on an Amazon Linux EC2 instance was successfully migrated to AWS RDS MySQL.As a result of the migration, the database became more secure, scalable, and reliable.By using AWS RDS, the maintenance overhead was reduced and application performance was improved.   
## Q1
* It means giving each service or user the minimum permissions required for his task using IAM 
* we should never use root account for daily tasks because it has full access to the AWS account and if an attacker hacked into the root account he has full access to do anything

## Q2
* Security group is used at instance level and its stateful
* NACL works at subnet level and its stateless (you'll have to configure inbound and outbound rules for each protocol) 
* NACL supports deny rules while security groups supports allow rules only (with an implicit deny at the end) 

## Q3
* High availability means making sure the system stays available with minimum downtime when a failure occurs
* Fault tolerance means the system keeps working even when a failure occurs with 0 downtime
* AZ achives high availability by distributing resources across AZs which means if one AZ fails another one can handle the traffic

## Q4
* EBS is a virtual hard disk that can be attached to an EC2 instance
  * example: storing OS to boot the EC2 instance or storing its files
* S3 stores data like docs, videos, images as objects inside buckets
  * example: storing images for a web application

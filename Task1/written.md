## Q1
* EC2 service will host the web application
* we can use **auto scaling group** to increase or decrease the number of EC2 depending on the traffic during fridays
* and the **application load balancer** will distribute the traffic across the instances

## Q2
* To store the product images we can use **S3 bucket** it's designed to store objects like images and it has high scalability
* to store structured customer data we can use **RDS** because it supports SQL and designed to store structured data

## Q3
* We can use private supnets (not adding the default route to the subnet routing table)
* we can also configure security group that only allows SQL queries for inbound traffic

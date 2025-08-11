---
title : "Create Network Load Balancer"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2.2 </b> "
---

#### Create Network Load Balancer
1. Access the EC2 Dashboard
 - Select **Load Balancers**
 - Select **Create Load Balancer**
  ![AWS Management Console](/images/create-nlb/1.png?featherlight=false&width=90pc)
 - In **Compare and select load balancer type**, choose **Create** under **Network Load Balancer**
 ![AWS Management Console](/images/create-nlb/1-01.png?featherlight=false&width=90pc)

#### Configure Network Load Balancer
1. Basic Configuration
 - **Load balancer name:** `MyNLB`
 - **Scheme:** Internet-facing
 - **Address type:** IPv4
 ![AWS Management Console](/images/create-nlb/01-01.png?featherlight=false&width=90pc)
2. Network mapping
 - **Availability Zones:** select all AZs with EC2
 ![AWS Management Console](/images/create-nlb/01-02.png?featherlight=false&width=90pc)
3. Security groups
 - Select **create a new security group**
 ![AWS Management Console](/images/create-nlb/01-03.png?featherlight=false&width=50pc)
 - **Security group name:** `load-balancer-sg`
 - **Description:** `Allow HTTP into NLB`
 - **VPC:** default
 ![AWS Management Console](/images/create-nlb/01-03-01.png?featherlight=false&width=90pc)
 - **Inbound rule:** allow HTTP (port 80) from anywhere
 - **Outbound rule:** leave as default
 ![AWS Management Console](/images/create-nlb/01-03-02.png?featherlight=false&width=90pc)
4. Create **Target Group** and attach **EC2**
 - In **Listener and Routing**, select **Create target group**
 ![AWS Management Console](/images/create-nlb/01-04.png?featherlight=false&width=90pc)
 - **Target type:** Instances
 - **Target group name:** `tg-nlb`
 - **Protocol:** HTTP
 - **Port:** 80
 - **Health check:** default
 ![AWS Management Console](/images/create-nlb/01-04-01.png?featherlight=false&width=90pc)
 ![AWS Management Console](/images/create-nlb/01-04-02.png?featherlight=false&width=90pc)
 - Select **Next**
 - In the **Create target group** window, select both created Instances, then select **Include as pending below**
 ![AWS Management Console](/images/create-nlb/01-04-03.png?featherlight=false&width=90pc)
 - Select **Create target group**
 ![AWS Management Console](/images/create-nlb/01-04-04.png?featherlight=false&width=90pc)
 - Target group creation successful notification
 ![AWS Management Console](/images/create-nlb/01-04-05.png?featherlight=false&width=90pc)
 - Go back to the original window, select the created **Target group**
 ![AWS Management Console](/images/create-nlb/01-04-06.png?featherlight=false&width=90pc)
 - Select **Create load balancer**
 ![AWS Management Console](/images/create-nlb/01-04-07.png?featherlight=false&width=90pc)
5. Verification
 - After successfully creating the NLB, copy the **DNS Name** and access it via a browser
 ![AWS Management Console](/images/create-nlb/01-04-08.png?featherlight=false&width=90pc)
 ![AWS Management Console](/images/create-nlb/01-04-09.png?featherlight=false&width=90pc)
6. Check load balancing
 - Access the NLB **DNS** multiple times (refresh continuously)
 - Observe the **"Hello World"** content switching between EC2 Instances → confirming the Load Balancer is working.

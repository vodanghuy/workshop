---
title : "Create EC2 Instances"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 2.1 </b> "
---

**Overview**
 - In this lab, we will create 2 **EC2 Instances** located in 2 different **Availability Zones**.

#### Create EC2 Instance

1. Access **EC2 Dashboard**
 - Find and select the **EC2** service in AWS Management Console
 ![AWS Management Console](/images/create-ec2/1.png?featherlight=false&width=90pc)
2. Launch a new Instance
 - Select **Instances** from the left menu
 - Click **Launch instances**
 ![AWS Management Console](/images/create-ec2/2.png?featherlight=false&width=90pc)
3. Name the Instance
 - In **Name and tags**, enter `WebServer01`
 ![AWS Management Console](/images/create-ec2/3.png?featherlight=false&width=90pc)
4. Choose an Amazon Machine Image (AMI)
 - Select **Quick Start**
 - Select **Amazon Linux 2**
 - Choose the appropriate AMI version
 ![AWS Management Console](/images/create-ec2/4.png?featherlight=false&width=90pc)
5. Configure Instance and Key Pair
 - Choose an appropriate **Instance Type**.
 - In **Key pair name - required**, select **Proceed without a key pair**
 ![AWS Management Console](/images/create-ec2/5.png?featherlight=false&width=90pc)
6. Configure Network Settings
 - **VPC:** select **default**
 - **Subnet:** choose the subnet with **Availability Zones: ap-southeast-1a**
 - **Auto-assign public IP:** Select **Enable**
 - **Security Group:** create a security group `nlb-sg` (allow HTTP and SSH)
 ![AWS Management Console](/images/create-ec2/6.png?featherlight=false&width=90pc)
 ![AWS Management Console](/images/create-ec2/6-01.png?featherlight=false&width=90pc)
7. Configure **Advanced details**
 - In **User data - optional**, enter the content as shown in the following image:
 - Click **Launch instance**
 ![AWS Management Console](/images/create-ec2/7.png?featherlight=false&width=90pc)
8. Confirm successful creation
![AWS Management Console](/images/create-ec2/8.png?featherlight=false&width=90pc)
9. Create the second Instance
 - Go back to **Instances**
 - Click **Launch instances**
10. Configure the Instance
 - **Name:** Enter `WebServer02`
 - Select **Amazon Linux 2** AMI
 - Choose the appropriate configuration
 ![AWS Management Console](/images/create-ec2/10.png?featherlight=false&width=90pc)
11. Configure Instance and Key Pair
 - Choose an appropriate **Instance Type**.
 - In **Key pair name - required**, select **Proceed without a key pair**
 ![AWS Management Console](/images/create-ec2/11.png?featherlight=false&width=90pc)
12. Configure Network Settings
 - **VPC:** select **default**
 - **Subnet:** choose the subnet with **Availability Zones: ap-southeast-1b**
 - **Auto-assign public IP:** Select **Enable**
 - **Security Group:** select the previously created **nlb-sg**
 ![AWS Management Console](/images/create-ec2/12.png?featherlight=false&width=90pc)
13. Configure **Advanced details**
 - In **User data - optional**, enter the content as shown in the following image:
 - Click **Launch instance**
 ![AWS Management Console](/images/create-ec2/13.png?featherlight=false&width=90pc)
14. Check the status of the 2 created instances
 - Wait about 5 minutes until **Status check** shows **2/2 checks passed**
 ![AWS Management Console](/images/create-ec2/14.png?featherlight=false&width=90pc)

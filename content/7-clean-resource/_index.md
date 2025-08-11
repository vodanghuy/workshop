---
title : "Clean Up Resources"
date :  "`r Sys.Date()`" 
weight : 7
chapter : false
pre : " <b> 7. </b> "
---
#### Clean Up Resources
**Note**: To avoid incurring unexpected charges, we need to delete all resources created during the lab in the correct order. Following the proper sequence helps prevent dependency errors between resources.

#### Terminate EC2 Instances
1. Go to the Amazon EC2 console.
 - In the left navigation pane, choose **Instances**.
 - Select all EC2 Instances related to the lab.
 - Choose **Instance state**.
 - Select **Terminate instance**.
![AWS Management Console](/images/clean/1.png?featherlight=false&width=50pc)
2. Confirm the termination.
![AWS Management Console](/images/clean/2.png?featherlight=false&width=50pc)

#### Delete Load Balancer and Target Group
1. Go to the Amazon EC2 console.
 - In the left navigation pane, choose **Load Balancers**.
 - Select all Load Balancers related to the lab.
 - Choose **Action**.
 - Select **Delete load balancer**.
 ![AWS Management Console](/images/clean/3.png?featherlight=false&width=50pc)
2. Confirm deletion of the Network Load Balancer.
![AWS Management Console](/images/clean/4.png?featherlight=false&width=50pc)
3. Go to the Amazon EC2 console.
 - In the left navigation pane, choose **Target Groups**.
 - Select all Target Groups related to the lab.
 - Choose **Action**.
 - Select **Delete**.
![AWS Management Console](/images/clean/5.png?featherlight=false&width=50pc)
4. Confirm deletion of the Target Group.
![AWS Management Console](/images/clean/6.png?featherlight=false&width=50pc)

#### Delete Alarms
1. Go to the Amazon CloudWatch console.
 - In the left navigation pane, choose **All alarms**.
 - Select all alarms related to the lab.
 - Choose **Action**.
 - Select **Delete**.
 ![AWS Management Console](/images/clean/7.png?featherlight=false&width=50pc)
2. Confirm.
 ![AWS Management Console](/images/clean/8.png?featherlight=false&width=50pc)

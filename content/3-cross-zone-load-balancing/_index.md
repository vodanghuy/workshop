---
title : "Deploy Cross-Zone Load Balancing"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

#### Concept
**Cross-Zone Load Balancing** allows the NLB to send traffic to all targets in all Availability Zones (AZs), instead of only sending to targets in the same AZ as the client. This is especially useful when the number of targets in each AZ is uneven.

#### Benefits
- Evenly distributes traffic → optimizes resource usage.
- Reduces the risk of overloading a single AZ.
- Improves service availability.

#### Implementation Steps
1. Go to **AWS Management Console** → **EC2** → **Load Balancers**.
   ![AWS Management Console](/images/cross-zone/01.png?featherlight=false&width=50pc)
2. Select your NLB → **Edit load balancer attributes**.
   ![AWS Management Console](/images/cross-zone/02.png?featherlight=false&width=90pc)
3. Enable the **Cross-Zone Load Balancing** option.
![AWS Management Console](/images/cross-zone/03.png?featherlight=false&width=90pc)
4. Save the configuration.
![AWS Management Console](/images/cross-zone/04.png?featherlight=false&width=90pc)

{{% notice tip %}}
If Cross-Zone Load Balancing is enabled, inter-AZ data transfer costs will apply.
{{% /notice %}}

---
title : "Tune Health Check"
date :  "`r Sys.Date()`" 
weight : 5
chapter : false
pre : " <b> 5. </b> "
---
#### Concept
**Health Check** determines the status of a target. If a target fails the health check, the NLB will automatically stop sending traffic to that target.

#### Benefits
- Reduces downtime when a target encounters issues.
- Shortens traffic redirection time.
- Ensures requests are only sent to healthy servers.

#### Implementation Steps
1. Go to **Target Groups** → select your target group.
![AWS Management Console](/images/health-check/1.png?featherlight=false&width=50pc)
2. Select the **Health checks** tab → **Edit**.
![AWS Management Console](/images/health-check/2.png?featherlight=false&width=50pc)
3. Configure:
   - Protocol: `HTTP` or `TCP`.
   - Path: `/health` (if using HTTP).
   - Interval: 10 seconds (or lower for real-time applications).
   - Healthy threshold: 2.
   - Unhealthy threshold: 2.
![AWS Management Console](/images/health-check/3.png?featherlight=false&width=50pc)
![AWS Management Console](/images/health-check/3-01.png?featherlight=false&width=50pc)
4. Save the configuration and check the target status.
![AWS Management Console](/images/health-check/4.png?featherlight=false&width=50pc)

{{% notice tip %}}
Setting the `Interval` too low can consume more resources; only use it for fast failover scenarios.
{{% /notice %}}

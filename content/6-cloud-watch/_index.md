---
title : "Monitor NLB with CloudWatch"
date :  "`r Sys.Date()`" 
weight : 6
chapter : false
pre : " <b> 6. </b> "
---
#### Concept
**Amazon CloudWatch** provides metrics and logs to monitor the performance of an NLB.

#### Key Metrics
- `ActiveFlowCount`: Current number of active connections.
- `NewFlowCount`: Number of new connections.
- `HealthyHostCount`: Number of healthy targets.
- `UnHealthyHostCount`: Number of unhealthy targets.

#### Steps
1. Go to **CloudWatch** → **Metrics** → **NetworkELB**.
![Health Check Setting](/images/cloud-watch/1.png?featherlight=false&width=90pc)
2. Select the metrics you want to monitor.
![Health Check Setting](/images/cloud-watch/2.png?featherlight=false&width=90pc)
3. Create an **Alarm** to send alerts via Email/SNS when:
   - `UnHealthyHostCount > 0`
   - `ActiveFlowCount` exceeds the threshold.
![Health Check Setting](/images/cloud-watch/3.png?featherlight=false&width=90pc)
![Health Check Setting](/images/cloud-watch/4.png?featherlight=false&width=90pc)
![Health Check Setting](/images/cloud-watch/5.png?featherlight=false&width=90pc)
![Health Check Setting](/images/cloud-watch/6.png?featherlight=false&width=90pc)
5. Alarm created successfully.
![Health Check Setting](/images/cloud-watch/7.png?featherlight=false&width=90pc)

{{% notice note %}}
Combine CloudWatch Alarms with **AWS SNS** to receive incident notifications via Email/SMS.
{{% /notice %}}

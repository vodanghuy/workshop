---
title : "Introduction"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 1. </b> "
---

#### Overview
In this lab, you will deploy and configure a **Network Load Balancer (NLB)** with advanced settings to optimize system performance, availability, and security. The advanced features will include:
- **Cross-Zone Load Balancing**: evenly distribute traffic across Availability Zones.
- **SSL Termination**: handle traffic encryption/decryption at the load balancer level.
- **Health Check Tuning**: fine-tune backend health check parameters.
- **Monitoring with CloudWatch**: monitor performance and detect issues early.
This lab will help you both understand the operating principles of NLB and grasp the basic yet important configuration steps before moving on to more advanced settings.

#### AWS Network Load Balancer (NLB)
**AWS Network Load Balancer** is a load balancing service that operates at the Transport layer (Layer 4) of the OSI model, designed to handle millions of requests per second with ultra-low latency. The main function of NLB is to distribute TCP, UDP, and TLS traffic to multiple targets such as EC2 instances, IP addresses, or Application Load Balancers.

![Create Account](/images/introdution/1.png?featherlight=false&width=50pc)

{{% notice note %}}
You need to have basic AWS knowledge and have deployed NLB at a basic level before performing this lab.
{{% /notice %}}

---

#### Cross-Zone Load Balancing
**Cross-Zone Load Balancing** allows the NLB to distribute traffic to all targets in all Availability Zones, instead of only sending traffic to targets in the same AZ. This helps prevent overload in a single AZ, maximizes backend resource utilization, and reduces downtime risks when an AZ experiences degraded performance.

#### SSL Termination
**SSL Termination** helps reduce backend load by processing TLS encryption and decryption at the load balancer.  
You can:
- Use certificates from **AWS Certificate Manager (ACM)**.
- Automatically renew certificates.
- Support multiple domains (SNI – Server Name Indication).

#### Health Check Tuning
By default, health checks may respond slowly or may not be suitable for your application. Therefore, you should adjust the check interval (`Interval`) and healthy/unhealthy thresholds (`Healthy/Unhealthy Threshold`), choose the correct health check port and path, and at the same time reduce failover time when a target fails.

#### Monitoring with CloudWatch
Monitoring the NLB helps you:
- Track connection counts, latency, and target health status.
- Detect issues early and automatically trigger alerts.
- Analyze trends to optimize configuration.

#### Main Contents

1. [Introduction](1-introdution/)
2. [Preparation Steps](2-preparation/)
3. [Deploy Cross-Zone Load Balancing](3-cross-zone-load-balancing/)
4. [Configure SSL Termination with ACM](4-ssl-termination/)
5. [Tune Health Check](5-health-check/)
6. [Monitor NLB with CloudWatch](6-cloud-watch/)
7. [Clean Up Resources](7-clean-resource/)

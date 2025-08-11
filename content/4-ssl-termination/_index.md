---
title : "Configure SSL Termination with ACM"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 4. </b> "
---
#### Concept
**SSL Termination** is the process of decrypting TLS/SSL traffic at the NLB instead of the backend server. This reduces load on the backend and enables centralized certificate management via **AWS Certificate Manager (ACM)**.

#### Benefits
- Reduces CPU usage on backend servers.
- Simplifies certificate management and renewal.
- Supports multiple domains (SNI).

#### Implementation Steps
1. Open **AWS Certificate Manager**.
2. Select **Request a certificate** → enter your domain (e.g., `example.com`), validate via DNS or Email.
3. Once the certificate is issued, go to your NLB → **Listeners** → **Add listener** (Protocol: TLS).
4. Select the certificate issued from ACM.
5. Save the configuration and test the HTTPS connection.

---
title : "Tạo Network Load Balancer"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2.2 </b> "
---

#### Tạo Network Load Balancer
1. Truy cập EC2 Dashboard
 - Chọn **Load Balancers**
 - Chọn **Create Load Balancer**
  ![AWS Management Console](/images/create-nlb/1.png?featherlight=false&width=90pc)
 - Ở mục **Compare and select load balancer type**, chọn **Create** ở mục **Network Load Balancer**
 ![AWS Management Console](/images/create-nlb/1-01.png?featherlight=false&width=90pc)

#### Cấu hình Network Load Balancer
1. Basic Configuration
 - **Load balancer name:** `MyNLB`
 - **Scheme:** Internet-facing
 - **Address type:** IPv4
 ![AWS Management Console](/images/create-nlb/01-01.png?featherlight=false&width=90pc)
2. Network mapping
 - **Availability Zones:** chọn tất cả AZ có EC2
 ![AWS Management Console](/images/create-nlb/01-02.png?featherlight=false&width=90pc)
3. Security groups
 - Chọn **create a new security group**
 ![AWS Management Console](/images/create-nlb/01-03.png?featherlight=false&width=50pc)
 - **Security group name:** `load-balancer-sg`
 - **Description:** `Allow HTTP into NLB`
 - **VPC:** default
 ![AWS Management Console](/images/create-nlb/01-03-01.png?featherlight=false&width=90pc)
 - **Inbound rule:** cho phép HTTP (port 80) từ anywhere
 - **Outbound rule:** để mặc định
 ![AWS Management Console](/images/create-nlb/01-03-02.png?featherlight=false&width=90pc)
4. Tạo **Target Group** và gắn **EC2**
 - Trong phần **Listener and Routing**, chọn **Create target group**
 ![AWS Management Console](/images/create-nlb/01-04.png?featherlight=false&width=90pc)
 - **Target type:** Instances
 - **Target group name:** `tg-nlb`
 - **Protocol:** HTTP
 - **Port:** 80
 - **Health check:** mặc định
 ![AWS Management Console](/images/create-nlb/01-04-01.png?featherlight=false&width=90pc)
 ![AWS Management Console](/images/create-nlb/01-04-02.png?featherlight=false&width=90pc)
 - Chọn **Next**
 - Ở cửa sổ **Create target group**, chọn cả 2 Instance đã tạo sau đó chọn **Include as pending below**
 ![AWS Management Console](/images/create-nlb/01-04-03.png?featherlight=false&width=90pc)
 - Chọn **Create target group**
 ![AWS Management Console](/images/create-nlb/01-04-04.png?featherlight=false&width=90pc)
 - Thông báo tạo thành công **Target group**
 ![AWS Management Console](/images/create-nlb/01-04-05.png?featherlight=false&width=90pc)
 - Quay lại cửa sổ ban đầu, chọn **Target group** đã tạo
 ![AWS Management Console](/images/create-nlb/01-04-06.png?featherlight=false&width=90pc)
 - Chọn **Create load balancer**
 ![AWS Management Console](/images/create-nlb/01-04-07.png?featherlight=false&width=90pc)
5. Kiểm tra
 - Sau khi đã tạo thành công NLB, copy **DNS Name** và truy cập từ trình duyệt
 ![AWS Management Console](/images/create-nlb/01-04-08.png?featherlight=false&width=90pc)
 ![AWS Management Console](/images/create-nlb/01-04-09.png?featherlight=false&width=90pc)
6. Kiểm tra cân bằng tải
 - Truy cập **DNS** của NLB nhiều lần (refresh liên tục)
 - Quan sát nội dung **""Hello World""** thay đổi qua lại giữa các EC2 Instance -> xác nhận Load Balancer hoạt động.
 

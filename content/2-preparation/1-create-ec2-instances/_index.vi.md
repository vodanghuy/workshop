---
title : "Tạo máy chủ EC2"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 2.1 </b> "
---

**Tổng quan**
 - Trong bài lab này, chúng ta sẽ tạo 2 **EC2 Instances** nằm ở 2 **Availability Zones** khác nhau.

#### Tạo EC2 Instance

1. Truy cập **EC2 Dashboard**
 - Tìm và chọn dịch vụ **EC2** trong AWS Management Console
 ![AWS Management Console](/images/create-ec2/1.png?featherlight=false&width=90pc)
2. Khởi tạo Instance mới
 - Chọn **Instances** từ menu bên trái
 - Click **Launch instances**
 ![AWS Management Console](/images/create-ec2/2.png?featherlight=false&width=90pc)
3. Đặt tên Instance
 - Tại **Name and tags**, nhập `WebServer01`
 ![AWS Management Console](/images/create-ec2/3.png?featherlight=false&width=90pc)
4. Chọn Amazon Machine Image (AMI)
 - Chọn **Quick Start**
 - Chọn **Amazon Linux 2**
 - Chọn phiên bản AMI phù hợp
 ![AWS Management Console](/images/create-ec2/4.png?featherlight=false&width=90pc)
5. Cấu hình Instance và Key Pair
 - Chọn **Instance Type** phù hợp.
 - Tại **Key pair name - required**, chọn **Proceed without a key pair**
 ![AWS Management Console](/images/create-ec2/5.png?featherlight=false&width=90pc)
6. Thiết lập Network Settings
 - **VPC:** chọn **default**
 - **Subnet:** chọn subnet có **Availability Zones: ap-southeast-1a**
 - **Auto-assign public IP:** Chọn **Enable**
 - **Security Group:** tạo security group `nlb-sg` (cho phép HTTP và SSH)
 ![AWS Management Console](/images/create-ec2/6.png?featherlight=false&width=90pc)
 ![AWS Management Console](/images/create-ec2/6-01.png?featherlight=false&width=90pc)
7. Thiết lập **Advanced details**
 - Tại **User data - optional**, nhập nội dung theo ảnh sau:
 - Click **Launch instance**
 ![AWS Management Console](/images/create-ec2/7.png?featherlight=false&width=90pc)
8. Xác nhận khởi tạo thành công
![AWS Management Console](/images/create-ec2/8.png?featherlight=false&width=90pc)
9. Khởi tạo Instance thứ hai
 - Quay lại **Instances**
 - Click Launch instances
10. Cấu hình Instance
 - **Name:** Nhập `WebServer02`
 - Chọn **Amazon Linux 2** AMI
 - Chọn cấu hình phù hợp
 ![AWS Management Console](/images/create-ec2/10.png?featherlight=false&width=90pc)
11. Cấu hình Instance và Key Pair
 - Chọn **Instance Type** phù hợp.
 - Tại **Key pair name - required**, chọn **Proceed without a key pair**
 ![AWS Management Console](/images/create-ec2/11.png?featherlight=false&width=90pc)
12. Thiết lập Network Settings
 - **VPC:** chọn **default**
 - **Subnet:** chọn subnet có **Availability Zones: ap-southeast-1b**
 - **Auto-assign public IP:** Chọn **Enable**
 - **Security Group:** chọn **nlb-sg** đã tạo trước đó
 ![AWS Management Console](/images/create-ec2/12.png?featherlight=false&width=90pc)
13. Thiết lập **Advanced details**
 - Tại **User data - optional**, nhập nội dung theo ảnh sau:
 - Click **Launch instance**
 ![AWS Management Console](/images/create-ec2/13.png?featherlight=false&width=90pc)
14. Kiểm tra trạng thái của 2 instance đã tạo
 - Đợi khoảng 5 phút cho đến khi **Status check** hiển thị **2/2 checks passed**
 ![AWS Management Console](/images/create-ec2/14.png?featherlight=false&width=90pc)
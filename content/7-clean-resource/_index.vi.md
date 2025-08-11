---
title : "Dọn dẹp tài nguyên"
date :  "`r Sys.Date()`" 
weight : 7
chapter : false
pre : " <b> 7. </b> "
---
#### Dọn dẹp tài nguyên
 **Thông tin**: Để tránh phát sinh chi phí không mong muốn, chúng ta cần xóa tất cả tài nguyên đã tạo trong bài lab theo thứ tự phù hợp. Việc xóa theo đúng thứ tự sẽ giúp tránh các lỗi phụ thuộc giữa các tài nguyên.
#### Terminate các EC2 Instance
1. Truy cập Amazon EC2 console tại địa chỉ EC2
 - Trên thanh điều hướng bên trái, chọn Instances
 - Chọn tất cả EC2 Instance liên quan tới bài lab
 - Chọn Instance state
 - Chọn Terminate instance
![AWS Management Console](/images/clean/1.png?featherlight=false&width=50pc)
2. Xác nhận Terminate
![AWS Management Console](/images/clean/2.png?featherlight=false&width=50pc)
#### Xóa Load Balancer và Target Group
1. Truy cập Amazon EC2 console tại địa chỉ EC2
 - Trên thanh điều hướng bên trái, chọn Load Balancers
 - Chọn tất cả Load Balancer liên quan tới bài lab
 - Chọn Action
 - Chọn Delete load balancer
 ![AWS Management Console](/images/clean/3.png?featherlight=false&width=50pc)
2. Xác nhận xóa Network Load Balancer
![AWS Management Console](/images/clean/4.png?featherlight=false&width=50pc)
3. Truy cập Amazon EC2 console tại địa chỉ EC2
 - Trên thanh điều hướng bên trái, chọn Target Groups
 - Chọn tất cả Target group liên quan tới bài lab
 - Chọn Action
 - Chọn Delete
![AWS Management Console](/images/clean/5.png?featherlight=false&width=50pc)
4. Xác nhận xóa Target Group
![AWS Management Console](/images/clean/6.png?featherlight=false&width=50pc)
#### Xóa Alarm
1. Truy cập Amazon CloudWatch console
 - Trên thanh điều hướng bên trái, chọn All alarms
 - Chọn tất cả alarms liên quan tới bài lab
 - Chọn Action
 - Chọn Delete
 ![AWS Management Console](/images/clean/7.png?featherlight=false&width=50pc)
2. Xác nhận
 ![AWS Management Console](/images/clean/8.png?featherlight=false&width=50pc)
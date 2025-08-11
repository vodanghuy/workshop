---
title : "Triển khai Cross-Zone Load Balancing"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

#### Khái niệm
**Cross-Zone Load Balancing** cho phép NLB gửi lưu lượng đến tất cả các targets trong mọi Availability Zone (AZ), thay vì chỉ gửi đến các targets trong cùng AZ với client. Điều này đặc biệt hữu ích khi số lượng target ở các AZ không đều nhau.

#### Lợi ích
- Phân phối tải đều → tối ưu sử dụng tài nguyên.
- Giảm nguy cơ quá tải ở một AZ.
- Cải thiện tính sẵn sàng của dịch vụ.

#### Các bước thực hiện
1. Truy cập **AWS Management Console** → **EC2** → **Load Balancers**.
   ![AWS Management Console](/images/cross-zone/01.png?featherlight=false&width=50pc)
2. Chọn NLB của bạn → **Edit load balancer attributes**.
   ![AWS Management Console](/images/cross-zone/02.png?featherlight=false&width=90pc)
3. Bật tùy chọn **Cross-Zone Load Balancing**.
![AWS Management Console](/images/cross-zone/03.png?featherlight=false&width=90pc)
4. Lưu cấu hình.
![AWS Management Console](/images/cross-zone/04.png?featherlight=false&width=90pc)

{{% notice tip %}}
Nếu bật Cross-Zone Load Balancing, chi phí lưu lượng giữa các AZ (inter-AZ data transfer) sẽ được tính thêm.
{{% /notice %}}
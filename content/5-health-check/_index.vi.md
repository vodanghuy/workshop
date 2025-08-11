---
title : "Tinh chỉnh Health Check"
date :  "`r Sys.Date()`" 
weight : 5
chapter : false
pre : " <b> 5. </b> "
---
#### Khái niệm
**Health Check** xác định tình trạng của target. Nếu một target fail health check, NLB sẽ tự động ngừng gửi lưu lượng tới target đó.

#### Lợi ích
- Giảm downtime khi target gặp sự cố.
- Rút ngắn thời gian chuyển hướng lưu lượng.
- Đảm bảo chỉ gửi request đến server khỏe mạnh.

#### Các bước thực hiện
1. Vào **Target Groups** → chọn target group của bạn.
![AWS Management Console](/images/health-check/1.png?featherlight=false&width=50pc)
2. Chọn tab **Health checks** → **Edit**.
![AWS Management Console](/images/health-check/2.png?featherlight=false&width=50pc)
3. Cấu hình:
   - Protocol: `HTTP` hoặc `TCP`.
   - Path: `/health` (nếu dùng HTTP).
   - Interval: 10 giây (hoặc thấp hơn cho ứng dụng real-time).
   - Healthy threshold: 2.
   - Unhealthy threshold: 2.
![AWS Management Console](/images/health-check/3.png?featherlight=false&width=50pc)
![AWS Management Console](/images/health-check/3-01.png?featherlight=false&width=50pc)
4. Lưu cấu hình và kiểm tra trạng thái target.
![AWS Management Console](/images/health-check/4.png?featherlight=false&width=50pc)

{{% notice tip %}}
Giá trị `Interval` quá thấp có thể gây tốn tài nguyên, chỉ nên dùng khi cần failover nhanh.
{{% /notice %}}
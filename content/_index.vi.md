---
title : "Cấu hình nâng cao Network Load Balancer"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
---

# Cấu hình nâng cao network load balancer

#### Tổng quan
Trong bài lab này, bạn sẽ triển khai và cấu hình **Network Load Balancer (NLB)** với các thiết lập nâng cao nhằm tối ưu hiệu suất, độ sẵn sàng và tính bảo mật của hệ thống. Các tính năng nâng cao sẽ bao gồm:
- **Cross-Zone Load Balancing**: phân phối tải đều giữa các Availability Zone.
- **SSL Termination**: xử lý mã hóa/giải mã lưu lượng ở cấp load balancer.
- **Health Check Tuning**: tinh chỉnh thông số kiểm tra tình trạng backend.
- **Monitoring với CloudWatch**: giám sát hiệu suất và phát hiện sự cố sớm.
Bài lab này giúp bạn vừa hiểu rõ nguyên lý hoạt động của NLB, vừa nắm được các thao tác cấu hình cơ bản nhưng quan trọng trước khi tiến tới các thiết lập nâng cao hơn.


#### AWS Network Load Balancer (NLB)
**AWS Network Load Balancer** là dịch vụ cân bằng tải hoạt động ở tầng 4 (Transport layer) của mô hình OSI, được thiết kế để xử lý hàng triệu yêu cầu mỗi giây với độ trễ cực thấp. Chức năng chính của NLB là phân phối lưu lượng TCP, UDP và TLS đến nhiều mục tiêu (targets) như EC2 instances, địa chỉ IP hoặc Application Load Balancer.

![Create Account](/images/introdution/1.png?featherlight=false&width=50pc)

{{% notice note %}}
Bạn cần có kiến thức cơ bản về AWS và đã triển khai NLB ở mức cơ bản trước khi thực hiện bài lab này.
{{% /notice %}}

---

#### Cross-Zone Load Balancing
**Cross-Zone Load Balancing** cho phép NLB phân phối lưu lượng đến tất cả các targets trong mọi Availability Zone, thay vì chỉ gửi tới target trong cùng AZ. Điều này giúp tránh tình trạng một AZ quá tải, tận dụng tối đa tài nguyên backend và giảm rủi ro downtime khi một AZ giảm hiệu suất.

#### SSL Termination
**SSL Termination** giúp giảm tải cho backend bằng cách xử lý mã hóa và giải mã TLS tại load balancer.  
Bạn có thể:
- Sử dụng chứng chỉ từ **AWS Certificate Manager (ACM)**.
- Tự động gia hạn chứng chỉ.
- Hỗ trợ nhiều domain (SNI – Server Name Indication).

#### Health Check Tuning
Mặc định, health check có thể chậm phản hồi hoặc chưa phù hợp với ứng dụng của bạn.Vì thế bạn nên điều chỉnh khoảng kiểm tra (`Interval`) và ngưỡng thành công/thất bại (`Healthy/Unhealthy Threshold`), chọn cổng và đường dẫn health check chính xác và đồng thời giảm thời gian failover khi target bị lỗi.




#### Monitoring với CloudWatch
Giám sát NLB giúp bạn:
- Theo dõi số lượng kết nối, độ trễ và tình trạng target.
- Phát hiện sự cố sớm và tự động cảnh báo.
- Phân tích xu hướng để tối ưu cấu hình.


#### Nội dung chính

1. [Giới thiệu](1-introdution/)
2. [Các bước chuẩn bị](2-preparation/)
3. [Triển khai Cross-Zone Load Balancing](3-cross-zone-load-balancing/)
4. [Cấu hình SSL Termination với ACM](4-ssl-termination/)
5. [Tinh chỉnh Health Check](5-health-check/)
6. [Giám sát NLB với CloudWatch](6-cloud-watch/)
7. [Dọn dẹp tài nguyên](7-clean-resource/)

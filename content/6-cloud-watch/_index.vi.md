---
title : "Giám sát NLB với CloudWatch"
date :  "`r Sys.Date()`" 
weight : 6
chapter : false
pre : " <b> 6. </b> "
---
#### Khái niệm
**Amazon CloudWatch** cung cấp metrics và logs để theo dõi hiệu suất NLB.

#### Các metrics quan trọng
- `ActiveFlowCount`: số kết nối hiện tại.
- `NewFlowCount`: số kết nối mới.
- `HealthyHostCount`: số target khỏe mạnh.
- `UnHealthyHostCount`: số target bị lỗi.

#### Các bước thực hiện
1. Vào **CloudWatch** → **Metrics** → **NetworkELB**.
![Health Check Setting](/images/cloud-watch/1.png?featherlight=false&width=90pc)
2. Chọn metrics bạn muốn theo dõi.
![Health Check Setting](/images/cloud-watch/2.png?featherlight=false&width=90pc)
3. Tạo **Alarm** để gửi cảnh báo qua email/SNS khi:
   - `UnHealthyHostCount > 0`
   - `ActiveFlowCount` vượt ngưỡng.
![Health Check Setting](/images/cloud-watch/3.png?featherlight=false&width=90pc)
![Health Check Setting](/images/cloud-watch/4.png?featherlight=false&width=90pc)
![Health Check Setting](/images/cloud-watch/5.png?featherlight=false&width=90pc)
![Health Check Setting](/images/cloud-watch/6.png?featherlight=false&width=90pc)
5. Kết quả tạo thành công Alarm
![Health Check Setting](/images/cloud-watch/7.png?featherlight=false&width=90pc)
{{% notice note %}}
Kết hợp CloudWatch Alarm với **AWS SNS** để nhận thông báo sự cố qua email/SMS.
{{% /notice %}}
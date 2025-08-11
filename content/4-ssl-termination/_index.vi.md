---
title : "Cấu hình SSL Termination với ACM"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 4. </b> "
---
#### Khái niệm
**SSL Termination** là quá trình giải mã TLS/SSL tại NLB thay vì backend server. Việc này giảm tải cho backend và cho phép quản lý chứng chỉ tập trung qua **AWS Certificate Manager (ACM)**.

#### Lợi ích
- Giảm CPU usage trên backend.
- Dễ quản lý và gia hạn chứng chỉ.
- Hỗ trợ nhiều domain (SNI).

#### Các bước thực hiện
1. Mở **AWS Certificate Manager**.
2. Chọn **Request a certificate** → nhập domain (VD: `example.com`), xác thực qua DNS hoặc Email.
3. Sau khi chứng chỉ được cấp, truy cập NLB → **Listeners** → **Add listener** (Protocol: TLS).
4. Chọn chứng chỉ vừa cấp từ ACM.
5. Lưu cấu hình và kiểm tra kết nối HTTPS.
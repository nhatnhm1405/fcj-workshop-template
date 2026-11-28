---
title: "Các bài blogs đã đăng"
date: 2026-11-08
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Các bài viết kỹ thuật của tôi và thành viên cùng nhóm đã đăng, được ghi nhận theo nhóm, trong [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1 - Load Balancing và điểm nghẽn database]({{< relref "3-BlogsPosted/3.1-Blog1" >}})

**Ngày đăng:** 08/11/2026 · [Bài đăng Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2325121871586105)

Vì sao website vẫn chậm dù có ALB và nhiều EC2 healthy? Bài viết dùng tình huống các EC2 cùng truy vấn RDS để phân tích sức xử lý tầng ứng dụng, áp lực kết nối, health check và metric cần xem trước khi tăng máy. Trang bài viết có sơ đồ và ảnh xác nhận đã đăng.

### [Blog 2 - ALB định tuyến theo đường dẫn]({{< relref "3-BlogsPosted/3.2-Blog2" >}})

**Tác giả:** Nguyễn Huỳnh Minh Nhật · **Ngày đăng:** 19/11/2026 · [Bài đăng Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611743370451)

Bài viết phân tích việc tách luồng xem sản phẩm và tạo đơn vào hai target group với EC2 riêng sau một ALB. Nội dung gồm path-based routing, listener rule priority, khả năng cấp tài nguyên riêng, giới hạn khi còn dùng chung database và hướng kiểm chứng bằng metric. Mô hình mang tính giả định, chưa có kết quả load test.

### [Blog 3 (Group blog) - Upload lên S3 bằng Presigned URL]({{< relref "3-BlogsPosted/3.3-Blog3" >}})

**Người đăng:** KT Trang (cùng nhóm) · **Ngày đăng:** 04/11/2026 · [Bài đăng Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2325113631586929)

Blog của nhóm giải thích cách upload trực tiếp lên S3 private mà không chia sẻ access key cho client. Nội dung gồm cấp quyền từ backend, quyền người ký, thời hạn URL, object key, giới hạn kích thước và kiểm tra file sau upload. Trang bài viết có sơ đồ luồng upload và ảnh minh chứng đã đăng.

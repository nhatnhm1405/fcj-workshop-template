---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

Trong Tuần 9 (09–15/11/2026), tôi tiếp tục chuẩn bị demo của FCAJ Hackathon System (SEAL), tập trung vào dữ liệu minh họa, luồng frontend–backend và cách trình bày AI hỗ trợ chấm điểm.

### Mục tiêu tuần

- Chuẩn bị dữ liệu cho kịch bản đã xác định ở Tuần 8.
- Rà soát các bước giao diện, API, quyền và trạng thái cuộc thi cùng các thành viên liên quan.
- Làm rõ đầu vào, trạng thái xử lý và cách sử dụng kết quả AI trong phần chấm điểm.

### Nhật ký công việc theo ngày

Các buổi dự án được tổng hợp theo khoảng tuần thực hiện.

| Thứ | Công việc đã hoàn thành | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi dự án 1 | Chuẩn bị dữ liệu demo gồm đội thi, cuộc thi, rubric, repository mẫu và bài nộp để minh họa các bước đăng ký, nộp bài và chấm điểm. | 09–15/11/2026 | 09–15/11/2026 | Ghi nhận công việc cá nhân; [Proposal]({{< relref "2-Proposal" >}}) |
| Buổi dự án 2 | Rà luồng frontend–backend: đối chiếu thao tác trên giao diện với API, quyền của từng vai trò và trạng thái cuộc thi; ghi lại các điểm cần thống nhất để trao đổi với thành viên liên quan. | 09–15/11/2026 | 09–15/11/2026 | Ghi nhận công việc cá nhân; [Proposal]({{< relref "2-Proposal" >}}) |
| Buổi dự án 3 | Rà kịch bản AI hỗ trợ chấm: thống nhất đầu vào repository/rubric, trạng thái xử lý và cách hiển thị kết quả; làm rõ phần AI đưa ra gợi ý và phần giám khảo quyết định. | 09–15/11/2026 | 09–15/11/2026 | Ghi nhận công việc cá nhân; [Proposal]({{< relref "2-Proposal" >}}) |

### Kết quả đã ghi nhận

- Chuẩn bị dữ liệu minh họa gắn với kịch bản demo của nhóm.
- Rà soát các điểm kết nối giữa thao tác giao diện, API, quyền và trạng thái nghiệp vụ để phối hợp tích hợp.
- Làm rõ cách trình bày luồng AI hỗ trợ chấm và vai trò quyết định của giám khảo trong demo.

### Bài học rút ra

- Dữ liệu demo cần nhất quán giữa đội thi, bài nộp, rubric và trạng thái cuộc thi để các bước nối tiếp nhau hợp lý.
- Thống nhất giao diện và API cần bao gồm quyền truy cập và trạng thái nghiệp vụ; riêng luồng AI còn cần thể hiện thời gian chờ và kết quả xử lý.

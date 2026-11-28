---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

Trong Tuần 11 (23–29/11/2026), tôi tiếp tục vai trò Tech Lead và Full Stack Developer của FCAJ Hackathon System, tập trung tích hợp phần việc của nhóm, bổ sung hạ tầng AWS v3 và hoàn thiện các luồng AI, demo, email và bảo mật. Trong giai đoạn 24–27/11, tôi và Nguyễn Lê Hữu Khánh cùng hoàn thiện và chốt kiến trúc AWS cho toàn nhóm; sơ đồ được các admin phê duyệt ngày **27/11/2026**. Nội dung dưới đây dựa trên xác nhận hoạt động của tôi và commit của [repository dự án](https://github.com/nhatnhm1405/fcaj-hackathon-system), đồng thời ghi nhận hai buổi lên văn phòng ngày 25 và 27/11.

**Địa điểm văn phòng:** Bitexco Financial Tower, số 2 Hải Triều, phường Sài Gòn, TP.HCM.

### Mục tiêu tuần 11

- Cùng Nguyễn Lê Hữu Khánh hoàn thiện và chốt kiến trúc AWS của nhóm để được admin phê duyệt.
- Tích hợp các thay đổi backend, frontend và AI của nhóm vào nhánh phát triển.
- Bổ sung template hạ tầng v3, quy trình release và cấu hình OAuth/SES.
- Hoàn thiện luồng yêu cầu AI bất đồng bộ, dữ liệu demo và các biện pháp giới hạn truy cập.
- Cập nhật tài liệu triển khai trước hạn dự án 29/11/2026.

### Nhật ký công việc theo ngày

| Thứ | Công việc đã hoàn thành | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Ba–Thứ Sáu | Cùng Nguyễn Lê Hữu Khánh hoàn thiện và chốt kiến trúc AWS cho toàn nhóm trong giai đoạn 24–27/11. Sơ đồ kiến trúc được các admin phê duyệt ngày 27/11/2026. | 24/11/2026 | 27/11/2026 | Xác nhận trực tiếp của Nguyễn Huỳnh Minh Nhật ngày 28/11/2026 |
| 3 | Tích hợp phần backend v3 và tài liệu kiến trúc của thành viên backend qua PR #30; tích hợp giao diện landing page và branding FCAJ của thành viên frontend qua PR #31. Điều phối việc hợp nhất thay đổi giữa các phần của hệ thống. | 24/11/2026 | 24/11/2026 | [Tích hợp backend v3](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/645231f); [Tích hợp landing page](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/237d654) |
| 4 | Lên văn phòng (Completed). Bổ sung template CloudFormation v3, script release backend, workflow phát hành và runbook triển khai; thêm script bật/tắt OAuth. Tích hợp cập nhật dashboard/theme từ frontend và cập nhật AI worker của thành viên AI, cùng các thay đổi hạ tầng/OAuth vào develop. | 25/11/2026 | 25/11/2026 | Lịch chuyên cần cá nhân; [Hạ tầng và pipeline v3](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/a1d627b); [OAuth](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/72869d7); [Tích hợp frontend](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3760f17); [Tích hợp AI worker](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/bd76b1b) |
| 5 | Thêm template domain gửi email SES; chuyển giao diện AI Assist sang AI job API bất đồng bộ. Bổ sung demo waves từ đăng ký tới trao giải và chặn dùng trong sự kiện draft. Cải thiện đọc repository: chọn tối đa 50 file liên quan và hỗ trợ GitHub token tùy chọn. Để tiêu chí thuyết trình cho giám khảo, thêm giới hạn WAF cho login/OTP, tách địa chỉ người gửi email và bỏ urgent headers; bổ sung test cho các luồng liên quan. Tích hợp các thay đổi qua develop và main. | 26/11/2026 | 26/11/2026 | [SES](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/7ce14d4); [AI Assist frontend](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/83d19b6); [Demo waves](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c1eebd8), [Chặn draft](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/aade7f8); [Chọn source](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/0e849f6), [GitHub token](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/f003b38); [Tiêu chí giám khảo](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/865f367); [WAF](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/e6dee56); [Email](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/25e18bf); [Tích hợp main](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c0f469a) |
| 6 | Lên văn phòng (lịch chuyên cần: Completed). | 27/11/2026 | 27/11/2026 | Lịch chuyên cần cá nhân cung cấp ngày 28/11/2026 |
| Thứ Bảy | Tích hợp PR #57 cập nhật README của thành viên backend vào develop: tổng quan sản phẩm và hướng dẫn triển khai AWS v3. | 28/11/2026 | 28/11/2026 | [Tích hợp README](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/259bbe8); [Thay đổi README](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/ad6d71f) |

### Kết quả đã ghi nhận

- Tôi và Nguyễn Lê Hữu Khánh đã chốt kiến trúc AWS cho toàn nhóm sau quá trình hoàn thiện từ 24 đến 27/11; sơ đồ được các admin phê duyệt ngày **27/11/2026**.
- Có bộ template hạ tầng AWS v3 và pipeline release trong mã nguồn, kèm runbook và script cấu hình OAuth.
- Giao diện AI Assist sử dụng AI job API; bộ đọc source hỗ trợ chọn file liên quan và token GitHub tùy chọn.
- Bổ sung demo waves và kiểm soát trạng thái draft; tiêu chí thuyết trình vẫn do giám khảo đánh giá.
- Bổ sung cấu hình SES, giới hạn WAF cho login/OTP và điều chỉnh người gửi email.
- Tích hợp các phần việc frontend, backend và AI của nhóm; các thay đổi ngày 26/11 đã vào main. README ngày 28/11 mới ghi nhận tích hợp vào develop.
- Bổ sung các test frontend/backend/worker trong commit. Kết quả chạy test và triển khai được đối chiếu riêng với log, workflow và minh chứng thực tế.
- Lên văn phòng ngày 25 và 27/11; tổng chuyên cần đã ghi nhận: **12 buổi**, tính đến 28/11/2026.

### Bài học rút ra

- Luồng AI cần thống nhất giữa frontend, API quản lý job và worker; chỉnh một thành phần phải xem xét các thành phần còn lại.
- Tách rõ xử lý nghiệp vụ, dữ liệu demo và quyền giám khảo để tránh demo làm thay đổi trạng thái không phù hợp.
- Phân biệt tích hợp vào develop với phát hành qua main, và phân biệt mã kiểm thử với kết quả chạy kiểm thử.

### Minh chứng chuyên cần

{{< event-photo src="images/attendance/office-2026-11-25-27.png" alt="Lịch chuyên cần đánh dấu Completed vào ngày 25 và 27 tháng 11 năm 2026." caption="Hai buổi lên văn phòng đã hoàn thành ngày 25 và 27/11/2026." >}}

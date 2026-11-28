---
title: "Tự đánh giá"
date: 2026-11-28
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Tôi tham gia Workforce Bootcamp - First Cloud AI Journey tại Công ty TNHH Amazon Web Services Viet Nam, lớp FCAJ - FPT - Season 4, trong kỳ thực tập từ 14/09 đến 14/12/2026. Bản tự đánh giá này phản ánh công việc và trải nghiệm tính đến ngày 28/11/2026.

Mục tiêu ban đầu của tôi là tiếp cận công việc theo hướng DevOps Engineer và hiểu rõ hơn cách sử dụng AWS để triển khai, vận hành ứng dụng. Trong dự án SEAL Hackathon Management System on AWS, tôi đảm nhiệm vai trò Tech Lead và Full Stack Developer. Tôi vừa tham gia công việc kỹ thuật, vừa phối hợp các phần frontend, backend và AI của nhóm.

### Đóng góp và sự tiến bộ

Ở giai đoạn chuẩn bị, tôi xác định phạm vi, tạo các issue phân công đầu vào proposal và làm rõ phụ thuộc giữa thành viên. Trong Tuần 8–10, tôi chuẩn bị kịch bản và dữ liệu demo, rà luồng frontend–backend, quyền và trạng thái nghiệp vụ, trao đổi cách trình bày AI hỗ trợ chấm điểm, chạy thử demo và chuẩn bị phần giải thích kiến trúc. Những hoạt động này giúp tôi nhìn hệ thống theo một luồng sử dụng xuyên suốt, thay vì chỉ theo từng phần mã nguồn riêng lẻ. Chi tiết được ghi trong [Tuần 8]({{< relref "1-Worklog/1.8-Week8" >}}), [Tuần 9]({{< relref "1-Worklog/1.9-Week9" >}}) và [Tuần 10]({{< relref "1-Worklog/1.10-Week10" >}}).

Trong Tuần 11, tôi đóng góp template hạ tầng AWS v3, script và workflow release, cấu hình OAuth/SES, cùng các điều chỉnh cho AI Assist, demo, đọc repository, email và bảo mật. Tôi cũng tích hợp thay đổi của các thành viên qua GitHub. Công việc tích hợp giúp tôi nhận thấy trách nhiệm của Tech Lead bao gồm việc kiểm tra sự phù hợp giữa các thành phần và theo dõi đầu ra chung, bên cạnh phần mình trực tiếp thực hiện.

Từ 24 đến 27/11, tôi và Nguyễn Lê Hữu Khánh cùng hoàn thiện, chốt kiến trúc AWS cho nhóm; sơ đồ được các admin phê duyệt ngày 27/11/2026. Một bài học cụ thể là phải giải thích lựa chọn dịch vụ từ yêu cầu ứng dụng: RDS phù hợp với các quan hệ và ràng buộc của SEAL, còn EC2 và hướng cải tiến sang ECS cần được cân nhắc theo cách triển khai, vận hành. Tôi ghi nhận đây là sự tiến bộ trong tư duy thiết kế; việc phê duyệt sơ đồ và việc tích hợp mã vẫn cần được phân biệt với kết quả kiểm thử, vận hành. Các đóng góp được tổng hợp tại [Tuần 11]({{< relref "1-Worklog/1.11-Week11" >}}).

Bên cạnh dự án, tôi đã đăng hai blog cá nhân về database bottleneck phía sau ALB và path-based routing. Blog 3 (Group blog) do KT Trang đăng được ghi nhận riêng theo nhóm. Việc viết bài giúp tôi luyện cách phân tích một tình huống và trình bày giới hạn của giải pháp. Tôi cũng tham gia bốn sự kiện và có 12 buổi lên văn phòng được ghi nhận trong báo cáo. Các nội dung này được trình bày tại [Blogs Posted]({{< relref "3-BlogsPosted" >}}), [Events Participated]({{< relref "4-EventParticipated" >}}) và [Worklog]({{< relref "1-Worklog" >}}).

### Bảng tự đánh giá

Các mức dưới đây là tự đánh giá của tôi, đi kèm nhận xét về việc đã làm và phần cần tiếp tục cải thiện.

| STT | Tiêu chí | Nhận xét và căn cứ | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | Kiến thức và kỹ năng chuyên môn | Tôi đã liên hệ nghiệp vụ của SEAL với thiết kế AWS, tiêu biểu là lý do chọn RDS cho quan hệ giữa sự kiện, vòng, track, vai trò và bài nộp. Tôi vẫn cần đào sâu về vận hành, hiệu năng và kiểm chứng các tình huống lỗi. | ☐ | ✅ | ☐ |
| 2 | Khả năng học hỏi | Phần lớn chương trình yêu cầu tự học. Tôi đã kết hợp tìm hiểu dịch vụ AWS với dự án và tiếp thu góp ý kiến trúc từ admin; các sự kiện giúp tôi tiếp cận thêm kiến thức và kinh nghiệm thực tế. | ✅ | ☐ | ☐ |
| 3 | Chủ động | Tôi đã tạo issue phân công proposal, chuẩn bị kịch bản demo và tham gia tích hợp các phần của nhóm. Tôi cần chủ động theo dõi phần phụ thuộc và trao đổi với từng thành viên thường xuyên hơn. | ☐ | ✅ | ☐ |
| 4 | Tinh thần trách nhiệm | Tôi có đóng góp vào mã nguồn hạ tầng, luồng AI, demo và tài liệu, đồng thời điều phối tích hợp. Tôi cần theo sát đầu việc đến khi có kết quả kiểm chứng và báo sớm những vấn đề có thể ảnh hưởng tiến độ chung. | ☐ | ✅ | ☐ |
| 5 | Kỷ luật | Tôi đã có 12 buổi lên văn phòng được ghi nhận, nhưng vẫn cần cải thiện sự đều đặn trong tự học và quản lý công việc. Tôi cần bám lịch cá nhân, cập nhật tiến độ thường xuyên và giữ đúng các mốc đã cam kết. | ☐ | ☐ | ✅ |
| 6 | Tính cầu tiến | Tôi tiếp nhận góp ý của admin khi hoàn thiện kiến trúc cùng Hữu Khánh và nhìn lại lựa chọn compute. Hướng ECS được ghi nhận như một cơ hội cải tiến vận hành, cần tiếp tục đánh giá trước khi chuyển đổi. | ✅ | ☐ | ☐ |
| 7 | Giao tiếp | Tôi đã viết hai blog cá nhân, chuẩn bị nội dung demo và trao đổi về các quyết định kỹ thuật. Tôi cần trình bày vướng mắc, lý do lựa chọn và yêu cầu phối hợp ngắn gọn, rõ ràng hơn. | ☐ | ✅ | ☐ |
| 8 | Hợp tác nhóm | Nhóm nhìn chung phối hợp suôn sẻ; bất đồng ban đầu với một thành viên được giải quyết bằng trao đổi trực tiếp. Tôi cần giao việc thường xuyên hơn và duy trì kết nối với đầy đủ thành viên. | ☐ | ✅ | ☐ |
| 9 | Ứng xử chuyên nghiệp | Tôi coi trọng cách trao đổi tôn trọng với admin và teammate, đồng thời sẵn sàng lắng nghe ý kiến khác. Khi có bất đồng, tôi hướng đến việc trao đổi trực tiếp và tập trung vào cách phối hợp công việc. | ✅ | ☐ | ☐ |
| 10 | Tư duy giải quyết vấn đề | Tôi đã phân tích sự phù hợp của RDS với ràng buộc nghiệp vụ, phối hợp frontend/API/worker và điều chỉnh các luồng AI, demo, email, bảo mật. Bài học cần tiếp tục áp dụng là dùng kết quả kiểm chứng để đánh giá giải pháp. | ✅ | ☐ | ☐ |
| 11 | Đóng góp vào dự án/tổ chức | Tôi đóng góp template AWS v3, quy trình release, cấu hình OAuth/SES và các thay đổi ứng dụng; tích hợp công việc của các thành viên. Tôi cùng Hữu Khánh chốt kiến trúc được admin phê duyệt ngày 27/11/2026. | ✅ | ☐ | ☐ |
| 12 | Tổng thể | Tôi tiến bộ về kết nối kiến thức phần mềm với cloud và đóng góp vào dự án nhóm. Mức Khá phản ánh việc tôi còn cần củng cố kỷ luật cá nhân, chất lượng theo dõi công việc và khả năng điều phối toàn nhóm. | ☐ | ✅ | ☐ |

### Cần cải thiện và cách thực hiện

- Kỷ luật cá nhân là ưu tiên đầu tiên. Tôi cần lên lịch tự học và làm việc đều đặn, xác định đầu ra cho mỗi buổi và kiểm tra lại việc hoàn thành. Các mốc đã cam kết cần được theo dõi chủ động; khi có nguy cơ chậm, tôi cần báo sớm để nhóm điều chỉnh. Việc có mặt tại văn phòng cần đi cùng công việc và tiến độ cụ thể.
- Phân công và kết nối nhóm cần thường xuyên hơn. Với mỗi đầu việc, tôi cần thống nhất người phụ trách, đầu ra, thời hạn và phần phụ thuộc, rồi trao đổi tiến độ với từng thành viên. Tôi cần bảo đảm không ai bị bỏ sót trong phân công hoặc cập nhật thông tin, đồng thời dành chỗ để mọi người nêu khó khăn và đóng góp ý kiến.
- Kiểm chứng kỹ thuật cần gắn với từng thay đổi quan trọng. Tôi cần lưu kịch bản, điều kiện chạy và kết quả phù hợp như log hoặc workflow, đồng thời ghi rõ phần đã xác minh và phần còn cần kiểm tra. Điều này giúp đánh giá việc tích hợp bằng kết quả có thể đối chiếu.
- Quản lý tiến độ cần bám vào các điểm tích hợp giữa frontend, backend, AI và hạ tầng. Tôi cần chia nhỏ công việc và kiểm tra các phần phụ thuộc trước khi ghép luồng demo, tránh chỉ theo dõi mức hoàn thành riêng của từng thành viên.
- Giao tiếp và tài liệu cần giúp người khác tiếp tục được công việc. Khi báo vấn đề, tôi cần nêu rõ bối cảnh, cách tái hiện và phần cần hỗ trợ. Khi trình bày phương án AWS, tôi cần giải thích lý do chọn dịch vụ cùng đánh đổi về bảo mật, chi phí và vận hành, đồng thời cập nhật hướng dẫn theo mã nguồn hiện tại.

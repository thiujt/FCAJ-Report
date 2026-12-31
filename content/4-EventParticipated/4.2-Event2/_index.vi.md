---
title: "The Software Factory"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch "The Software Factory: Kỹ sư tương lai sẽ làm gì khi AI viết code thay bạn?"

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | The Software Factory: Kỹ sư tương lai sẽ làm gì khi AI viết code thay bạn? |
| Thời gian | 09:00, thứ Bảy 19/12/2026 |
| Địa điểm | Văn phòng AWS, tầng 26 Bitexco Financial Tower, phường Sài Gòn, TP. Hồ Chí Minh |
| Đơn vị tổ chức | Durrow Jones và First Cloud AI Journey (FCAJ) |
| Vai trò tham gia | Người tham dự |

Bài đăng về sự kiện: [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371811303583828/)

### Mục đích của sự kiện

Buổi chia sẻ dành cho sinh viên công nghệ, đặt câu hỏi: khi AI agent đảm nhận ngày càng nhiều phần lập trình, kỹ sư cần giỏi điều gì để vẫn làm chủ được phần mềm mình giao ra.

### Diễn giả

- **Durrow Jones**: trình bày mô hình The Software Factory
- Một diễn giả khách mời bí mật tham gia phần hỏi đáp

### Nội dung chính tiếp thu

- **Từ trợ lý viết code đến "nhà máy phần mềm".** Con đường đi từ AI-assisted coding (AI gợi ý từng đoạn), sang agentic development (agent tự làm cả một task), rồi Software Factory và Dark Factory. Ở mức cuối, agent, quy trình điều phối, bước kiểm chứng và con người chạy như một hệ thống chung, chứ không còn là một người ngồi chat với một công cụ.
- **Ba năng lực của kỹ sư thế hệ mới.** Kỹ sư có thể viết ít code hơn nhưng phải giỏi hơn ở ba việc: **Systems Thinking** (nhìn được cả hệ thống và chỗ các phần ảnh hưởng nhau), **Engineering Judgement** (biết khi nào kết quả của AI đúng, khi nào chỉ trông có vẻ đúng) và **System Ownership** (chịu trách nhiệm cho hệ thống đang chạy, kể cả phần do AI viết).
- **Nhìn bằng thực tế, không chạy theo hype.** Buổi chia sẻ đối chiếu cách các đội như Stripe, Shopify, OpenAI đưa agent vào quy trình, cùng góc nhìn từ Anthropic và The Pragmatic Engineer. Điểm chung là họ không bỏ bước kiểm chứng; họ đầu tư nhiều hơn vào test, review và quan sát hệ thống.
- Phần hỏi đáp với diễn giả khách mời và giao lưu với các bạn sinh viên khác ngay tại văn phòng AWS.

### Bài học rút ra và áp dụng vào dự án

- **Nhóm tôi đã làm một "nhà máy" nhỏ mà chưa gọi tên.** Trong dự án, mỗi công cụ AI có một vai riêng: một agent chính lập kế hoạch và viết code, một agent khác chỉ được review (không được sửa code), một công cụ khác lo phần giao diện trong phạm vi được giao. Quy tắc phân vai này được ghi rõ trong repo. Sau buổi này tôi hiểu đó chính là phần "quy trình điều phối" của Software Factory, và phần quan trọng là ranh giới giữa các vai chứ không phải số lượng công cụ.
- **Engineering Judgement là phần không giao cho AI được.** Tôi từ chối nhiều bản thiết kế giao diện do AI đề xuất vì trông giống dashboard mẫu, và lời review của AI cũng phải được kiểm chứng trước khi sửa. Lỗi alarm Heartbeat (trang 5.7) là ví dụ rõ nhất: cấu hình nhìn hợp lý, chỉ thử tắt nguồn dữ liệu thật mới thấy alarm báo trễ 4 giờ.
- **System Ownership.** Với vai trò chủ repo, tôi duyệt từng phase, đặt quy tắc giữ lượt deploy và gom các nhánh vào bản tích hợp. Dù code do ai hay công cụ nào viết, người duyệt vẫn phải hiểu và chịu trách nhiệm khi stack chạy sai.
- Điều tôi muốn làm tốt hơn: viết test và tiêu chí nghiệm thu trước khi giao việc cho AI, để kiểm chứng nhanh hơn thay vì đọc lại từng dòng code.

### Hình ảnh check-in

![Ảnh check-in sự kiện 19/12/2026](/images/4-Event/event2.jpg)

*Tôi (khoanh đỏ) chụp cùng bạn tại văn phòng AWS.*

![Phiên From Coding Agents towards the Software Factory](/images/4-Event/event2-talk.jpg)

*Tôi (khoanh đỏ) trong phiên "From Coding Agents towards the Software Factory".*

# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề và cột đầu để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh, trả lời câu hỏi học phí và lịch học trên Zalo OA và fanpage. | phần mềm | Chủ hoặc giám đốc trung tâm (giả định cần xác nhận) | Phần mềm chatbot, CRM và công cụ tự động hóa |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên AI trực tin nhắn buổi tối và cuối tuần, trả lời nội dung chuẩn, đặt lịch học thử và chuyển ca khó cho người. | nhân sự | Chủ hoặc giám đốc trung tâm (giả định cần xác nhận) | Hai tư vấn viên ca tối/cuối tuần, 18.000.000đ mỗi tháng theo đề A |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B gắn trợ lý với phần việc đang được hai tư vấn viên làm, nên người duyệt sẽ so với túi nhân sự và khoản 18.000.000đ/tháng trong đề. Chủ hoặc giám đốc trung tâm là giả định về người ký chi, cần xác nhận trong pilot.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn học phí, lịch khai giảng, kiểm tra trình độ và đặt lịch học thử ngoài giờ. |
| 2. Hôm nay ai làm | Hai tư vấn viên của trung tâm trực buổi tối/cuối tuần. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 2 × 9.000.000đ = 18.000.000đ/tháng theo đề A; chưa có số đo khách bỏ đi vì phản hồi trễ. |
| 4. Ai duyệt khoản đó | Chủ trung tâm hoặc giám đốc trung tâm; chức danh này là giả định để kiểm tra khi phỏng vấn khách. |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: Sản phẩm nhận hoặc Vẫn để người. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, lịch khai giảng và thông tin khóa học đã duyệt | Sản phẩm nhận | Chỉ trả lời từ nội dung do trung tâm duyệt. |
| Hỏi nhu cầu ban đầu, gửi bài kiểm tra trình độ và đề xuất lịch học thử | Sản phẩm nhận | Ca thiếu dữ liệu hoặc câu trả lời mơ hồ phải chuyển người. |
| Khiếu nại, ngoại lệ học phí và phụ huynh yêu cầu nói chuyện với người | Vẫn để người | Chuyển hội thoại cho tư vấn viên của trung tâm. |

## Định nghĩa một job

- Một job là: Một hội thoại tư vấn riêng trên Zalo OA hoặc fanpage được AI trả lời bằng thông tin trung tâm đã duyệt, không có yêu cầu gặp người, không chuyển tư vấn viên và không có nhân viên trả lời tiếp trong 24 giờ sau câu trả lời cuối của AI. Đếm một lần theo mã hội thoại; hội thoại được chuyển người không tính tiền.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có, câu hỏi được giải quyết mà phụ huynh không phải chờ tư vấn viên. |
| Đếm tự động được không? Đếm bằng gì? | Có, dùng mã hội thoại, trạng thái handoff và thời điểm câu trả lời cuối; loại trùng theo mã hội thoại. |
| Viết thành câu chặt được không? | Có, tính một job khi hội thoại kết thúc bằng câu trả lời AI và không phát sinh handoff hoặc phản hồi nhân viên trong 24 giờ. |

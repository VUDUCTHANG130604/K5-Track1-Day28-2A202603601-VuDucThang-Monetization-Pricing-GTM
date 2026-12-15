# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Các cam kết dữ liệu dưới đây là yêu cầu triển khai, chưa phải bằng chứng hệ thống đã vận hành.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ nên trả lời từ bảng học phí, lịch học và FAQ do trung tâm duyệt. Khi nguồn thiếu hoặc mâu thuẫn, khi phụ huynh khiếu nại, hoặc khi họ yêu cầu nhân viên, hội thoại phải chuyển cho tư vấn viên. Theo đề A, 70% containment là giả định để lập mô hình; repo hiện chưa có báo cáo eval chứng minh tỷ lệ đúng. Trước pilot cần lưu mẫu lỗi, kiểm tra 5% hội thoại và báo rõ số ca chuyển người.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Đề chưa chỉ định nhà cung cấp mô hình nên hiện chưa thể xác nhận chính sách lưu trữ hay huấn luyện. Chỉ bật pilot sau khi chọn API có điều khoản không dùng tin nhắn để huấn luyện, xác nhận thời hạn lưu và ký phụ lục xử lý dữ liệu với trung tâm. Không đưa dữ liệu cá nhân không cần thiết vào prompt; lưu bằng chứng điều khoản và cấu hình trước khi bán.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Điều khoản đề xuất là trung tâm có thể xuất lịch sử hội thoại và lịch học thử dạng CSV/JSON theo yêu cầu, sau đó dữ liệu chính bị xóa trong 30 ngày kể từ khi chấm dứt. Thời gian xóa bản sao lưu phải khớp hợp đồng với nhà cung cấp. Đây là chính sách cần đưa vào hợp đồng và kiểm thử trước pilot, chưa phải tính năng đã xác minh trong repo.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Chưa có trong repo này; Vũ Đức Thắng lập bộ câu hỏi kiểm thử và báo cáo containment/lỗi trước 18/12/2026 (hạn đề xuất). |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Chưa có trong repo này; Vũ Đức Thắng viết ma trận trách nhiệm và quyền tắt luồng trả lời trước 19/12/2026 (hạn đề xuất). |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Chưa có trong repo này; Vũ Đức Thắng ghi cổng chặn, điều kiện handoff và cách rollback trước 20/12/2026 (hạn đề xuất). |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Workbook cost/price có đủ API, retry, hạ tầng, QA, handoff, chi phí/job hoàn thành, giá và ngưỡng sống còn; toàn bộ dựa trên đề A, chưa phải số vận hành. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Chưa có trong repo này; Vũ Đức Thắng dựng dashboard containment, handoff, lỗi và lịch học thử trước 22/12/2026 (hạn đề xuất). |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Có khung báo cáo 4 dòng bên dưới; số liệu là tình huống đề A, chưa phải kết quả khách hàng thật. |

## Báo cáo tháng gửi người giữ tiền

Các số sau là ví dụ theo đề A. Báo cáo thực tế cần thay bằng log của trung tâm và không quy doanh thu cho AI nếu chưa đo attribution.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Hội thoại AI tự giải quyết | 2.100 / 3.000 (70%, giả định đề A) | Cho biết bao nhiêu tin nhắn ngoài giờ không cần tư vấn viên trả lời. |
| Hội thoại chuyển tư vấn viên | 900 (30%, giả định đề A) | Giúp trung tâm bố trí người cho ca khó và lời mời gặp người. |
| Lịch học thử được đặt | 180 (giả định đề A) | Đo số cơ hội tư vấn đi đến bước thử lớp; chưa chứng minh do AI tạo ra. |
| Học phí đăng ký dự kiến | 54 học viên × 6.000.000đ = 324.000.000đ (theo tỷ lệ 30%) | Cho thấy giá trị tiềm năng; cần kiểm tra đăng ký thực tế và attribution trước khi coi là doanh thu do trợ lý tạo. |

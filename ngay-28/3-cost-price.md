# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [3-cost-price.xlsx](3-cost-price.xlsx), tab cost và price.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ / hội thoại hoàn thành | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / hội thoại hoàn thành | price, B24 |
| Giá trần (cách bạn chọn) | 6.000 đ / hội thoại hoàn thành | price, B30 |
| Giá bán đề xuất | 6.000 đ / hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 69,7% | price, B21 |
| Ngưỡng sống còn | 53,1% containment | price, B34 |
| Eval hiện tại | 70,0% theo đề A, chưa xác minh trong repo | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm tiếp nhận 900 ca AI không xử lý xong; startup chỉ chịu QA nội bộ trên 5% hội thoại, nên chi phí chuyển người không nằm trong gói này.

## Giá trần: chọn cách nào

- Lý do chọn: Chi phí hai tư vấn viên là 18.000.000đ/tháng, tạo trần 9.000.000–12.600.000đ/tháng, tương đương tối đa 6.000đ/hội thoại hoàn thành ở mức 2.100 job. 180 lịch học thử × 30% × 6.000.000đ tạo 324.000.000đ học phí dự kiến; trần theo giá trị là 32.400.000–81.000.000đ/tháng. Chọn trần nhân công vì khách dễ đối chiếu với khoản lương hiện tại. Đây là trần tham chiếu, không phải tiết kiệm đã thực hiện vì 900 ca vẫn do người xử lý; chuyển đổi học thử và attribution cũng chưa được xác minh.

## Ngưỡng sống còn

- Một câu: Với giá 6.000đ/job, containment tối thiểu là 53,1% để đạt biên gộp 60%; mức 70,0% của đề cao hơn 16,9 điểm phần trăm. Đây là ngưỡng của biến thể A, với chi phí một tháng không đổi theo containment; cần tính lại nếu startup nhận xử lý ca chuyển người.

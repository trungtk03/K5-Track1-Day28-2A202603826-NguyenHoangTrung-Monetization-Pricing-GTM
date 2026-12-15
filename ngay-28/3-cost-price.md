# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / cuộc hội thoại hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000 đ / tháng (6.000 đ / cuộc hội thoại hoàn thành) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ / cuộc hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm tiếng Anh đã có sẵn đội tư vấn viên trực tiếp xử lý 30% ca chuyển người (900 cuộc ca khó/đàm phán ưu đãi/chốt khóa) nên khoản 5.400.000đ/tháng đó không nằm trong chi phí của startup — nếu chọn biến thể B gánh luôn chuyển người, tổng chi phí vọt lên 9.223.392đ/tháng (4.392đ/job, giá sàn 3× là 13.176đ/job — gấp 2,2 lần giá trần nhân công 6.000đ/job và phá vỡ mô hình).

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công ra 9,0 – 12,6 triệu đồng/tháng (50–70% quỹ lương 18.000.000đ của 2 tư vấn viên ca tối, tương đương 4.286 – 6.000đ/cuộc), còn trần theo giá trị ra 32,4 – 81,0 triệu đồng/tháng (10–25% doanh thu 324.000.000đ từ 180 lịch học thử × 30% × 6.000.000đ) — chênh nhau từ 2,6 đến 6,4 lần; ta chọn **trần theo nhân công (12.600.000đ/tháng hay 6.000đ/cuộc)** vì chủ trung tâm đối chiếu được ngay với bảng lương ca tối 18 triệu đồng mà không thể bác bỏ, còn doanh thu học phí có sự đóng góp của quảng cáo Facebook, thương hiệu và nhân viên chốt trực tiếp.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn là containment ≥ **54,9%** để giữ biên lãi gộp ≥ 60% ở giá bán 5.800đ/cuộc, trong khi eval hiện tại đạt **70,0%** (dư **15,1 điểm phần trăm**); nếu trung tâm mới triển khai tụt xuống dưới 54,9% (ví dụ ở 50% biên lãi gộp tụt còn 56,1%), hành động ưu tiên là tối ưu bộ tri thức/prompt để kéo containment trở lại trên 65% thay vì tăng giá vượt trần 6.000đ hay đổi sang biến thể HITL B.

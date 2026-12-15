# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 21h00–22h30 các tối trong tuần và tối Chủ nhật (khung cao điểm phụ huynh lướt mạng tìm lớp cho con sau bữa tối, chiếm phần lớn trong 45% hội thoại ngoài giờ 18h–23h). |
| Khách đang làm gì | Chủ trung tâm hoặc quản lý tuyển sinh kiểm tra hàng chục tin nhắn hỏi học phí và lịch học thử bị dồn ứ từ sau 18h, thấy tư vấn viên ca tối quá tải hoặc trả lời chậm khiến phụ huynh đã đọc nhưng bỏ đi sang trung tâm khác. |
| Đang nhìn vào app, kênh nào | Hộp thư Zalo OA, Meta Business Suite (fanpage Facebook) và màn hình Quản lý Tuyển sinh / Lead trên phần mềm quản lý trung tâm EduManager. |

## Điểm nhúng

- Sản phẩm nằm ở: Tiện ích tích hợp trực tiếp ngay trong module **Quản lý Tuyển sinh / CRM của phần mềm EduManager** và kết nối 1 chạm (OAuth) vào **Zalo OA cùng fanpage Facebook** của trung tâm — không dùng website riêng hay buộc quản lý tuyển sinh mở thêm ứng dụng tách rời.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.180.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 468,5 USD | channel, B14 |
| Ngân sách CAC | 100.279.296 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 4,0 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 55,2% | channel, B18 |

- Kết luận vùng chết: Doanh thu một khách **468,5 USD/tháng** (`12.180.000đ/tháng`) nằm trọn trong **vùng chết (50–1.000 USD/tháng)**. Dù trên công thức 12 tháng ngân sách CAC (`100.279.296đ`) gấp `4,0 lần` chi phí bán trực tiếp (`25.000.000đ`), mức giá ~12 triệu/tháng quá lớn để chủ trung tâm tự quẹt thẻ mua không cần tư vấn (khó làm PLG thuần) nhưng lại có rủi ro dòng tiền và tỷ lệ rời bỏ theo mùa tuyển sinh nếu nuôi đội sales trực tiếp đi gõ cửa từng trung tâm trong 90 ngày đầu; cách thoát vùng chết khả thi nhất là phân phối **Partner-led qua EduManager** để tận dụng sẵn tệp 1.200 trung tâm và giữ biên lãi gộp sau chia 30% ở mức an toàn **55,2%** (vượt mốc 50%).

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Với doanh thu 12.180.000đ/tháng (468,5 USD/tháng — trong vùng chết), đi Partner-led qua EduManager (đang có 1.200 trung tâm tiếng Anh) loại bỏ gần như toàn bộ 25.000.000đ chi phí đi bán trực tiếp mỗi trung tâm và đặt sản phẩm đúng điểm nhúng trên EduManager + Zalo OA/fanpage lúc 21h–22h30, trong khi sau khi chia 30% doanh thu cho đối tác (3.654.000đ/trung tâm/tháng), biên lãi gộp thuần vẫn đạt **55,2%** (lãi gộp ròng 4.702.608đ/trung tâm/tháng).
- Tên công ty đối tác: EduManager
- Đối tác được gì ngoài hoa hồng: Có thêm tính năng "Trợ lý AI tuyển sinh 24/7" tự động đẩy lead và lịch học thử thẳng vào CRM EduManager giúp tăng tỷ lệ giữ chân khách hàng (giảm churn) và vượt lên các phần mềm quản lý trung tâm đối thủ mà không mất 6–12 tháng tự xây dựng và vận hành đội kỹ thuật AI.
- Nếu họ bỏ mình ngày mai, họ mất gì: Họ mất ngay dòng doanh thu định kỳ ~3.654.000đ/trung tâm/tháng (tương đương ~438 triệu đồng/tháng nếu phủ 10% tệp 1.200 trung tâm) và khiến hàng chục đến hàng trăm trung tâm đang quen có trợ lý trực ca tối bị đứt gãy tuyển sinh, làm tăng bức xúc và nguy cơ rời bỏ chính phần mềm EduManager.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | Chốt thỏa thuận thử nghiệm với EduManager trong 14 ngày đầu và triển khai tận tay cho **5 trung tâm pilot**; đo tối thiểu **5.000 cuộc hội thoại** đạt containment ≥ 70%. | Founder (gặp trực tiếp ban giám đốc EduManager và 5 chủ trung tâm) + 1 Kỹ sư AI (cài đặt Zalo OA/fanpage, tinh chỉnh prompt). | Tự tay nhập bảng học phí/lịch khai giảng, đọc kiểm tra 100% ca lỗi trong 2 tuần đầu, thu dữ liệu containment thực tế, tỷ lệ đặt lịch học thử, tỷ lệ retry và thời gian phản hồi khung 18h–23h; kiểm chứng nhanh trong 2 tuần xem EduManager có thực sự giới thiệu được 15–20 trung tâm quan tâm hay không. |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Đạt **25 trung tâm trả phí** qua kênh tích hợp và đội chăm sóc khách hàng của EduManager (~304,5 triệu đồng doanh thu gộp/tháng, ~213,1 triệu đồng doanh thu thuần sau chia 30%). | Trưởng nhóm Đối tác (phối hợp đội CSM EduManager) + 1 Nhân sự Triển khai & QA. | Bật nút kích hoạt 1 chạm trong module Tuyển sinh EduManager kèm 2 buổi webinar hướng dẫn chung; theo dõi hàng tuần 3 đèn báo sớm (nối Day 27): containment từng trung tâm (vàng < 65%, đỏ < 55% sát ngưỡng sống còn 54,9%), tỷ lệ retry API (> 10% cảnh báo) và tỷ lệ kích hoạt xong trong 7 ngày đầu. |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Phủ **60–80 trung tâm tiếng Anh** trên EduManager (5–7% tệp 1.200 trung tâm) trước khi ký đối tác phần mềm giáo dục thứ hai hoặc sang ngách luyện thi/kỹ năng. | Founder + Trưởng nhóm Sản phẩm & Đối tác. | Điều kiện bắt buộc để mở rộng: tỷ lệ giữ chân khách tháng thứ 3 đạt ≥ 85%, containment trung bình toàn hệ thống ≥ 70%, biên lãi gộp sau chia đối tác giữ ổn định ≥ 55% trong 2 tháng liên tiếp và thời gian onboarding mỗi trung tâm mới dưới 3 ngày. |

# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Ở cấp độ hoàn thành hội thoại tư vấn, log Zalo OA/fanpage đo tự động chính xác cuộc AI tự giải quyết không có người can thiệp (`resolved_by_ai = true`, eval chạy thử đạt 70% = 2.100/3.000 cuộc); nhưng ở cấp độ kết quả kinh doanh cuối cùng (học viên đăng ký khóa 6.000.000đ hay đi học thử) thì chưa tách bạch được đóng góp của AI với quảng cáo Facebook, thương hiệu trung tâm và tư vấn viên chốt tại quầy. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Cao | Qua eval và chạy thử thực tế (Đề bài A), trợ lý AI tự xử lý trọn vẹn từ đầu đến cuối **70% cuộc hội thoại** (2.100/3.000 cuộc/tháng: trả lời học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử); chỉ 30% (900 cuộc) ca khó hoặc phụ huynh đòi gặp người mới chuyển tư vấn viên. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI tự trả lời và giải quyết hội thoại chăm sóc/tư vấn khách hàng trên chat; tự chuyển người khi ca khó hoặc khách muốn gặp nhân viên | Outcome theo cuộc hội thoại được giải quyết xong (per resolution / outcome; không tính phí ca chuyển người) | 0,99 USD / resolution chat (~25.740đ theo tỷ giá 26.000đ/USD); dùng kèm Helpdesk trả thêm ghế nền từ 29 USD/ghế/tháng | https://www.intercom.com/pricing | 15/12/2026 |
| Manychat | Nền tảng tự động hóa tin nhắn bán hàng và tư vấn trên Facebook Messenger, Instagram, WhatsApp được nhiều trung tâm giáo dục sử dụng | Hybrid theo bậc gói cố định + Usage theo số khách hàng tương tác trong tháng (Active Contacts) | Gói Pro 39 USD/tháng (~1.014.000đ) gồm 2.500 Active Contacts (trả năm 29 USD/tháng); vượt hạn mức tính thêm 0,05 USD/contact | https://manychat.com/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: **Usage — tính tiền theo một cuộc hội thoại hoàn thành** (cuộc hội thoại trợ lý AI tự giải quyết xong trên Zalo OA/fanpage theo định nghĩa job ở Trạm 1, không tính tiền cho 30% cuộc phải chuyển tư vấn viên).
2. Attribution và autonomy, bằng chứng: Hiện tại sản phẩm đạt **Autonomy mức Cao** (eval và chạy thử chứng minh AI tự hoàn thành 70% = 2.100/3.000 cuộc/tháng) và **Attribution mức Trung bình** (đếm chặt chẽ bằng log `resolved_by_ai` không có `handoff_to_human` ở cấp hội thoại, nhưng chưa chứng minh nhân quả ở cấp độ đóng học phí khóa học).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Lựa chọn này bám đúng vùng **Autonomy Cao × Attribution Trung bình** (chọn đếm theo việc AI hoàn thành thay vì Outcome "học viên đăng ký" hay "lịch học thử" để tránh tranh cãi khi phụ huynh nói biết trung tâm qua bạn bè, đồng thời tránh bán theo Seat vì trung tâm 3.000 inbox/tháng và trung tâm 10.000 inbox/tháng ngốn chi phí token chênh nhau nhiều lần); với thói quen chủ trung tâm tiếng Anh Việt Nam, trả theo số cuộc AI xử lý xong giúp họ đối chiếu trực tiếp với quỹ lương trực ca tối 18.000.000đ/tháng và yên tâm không bị tính oan tiền cho các ca AI trả lời không được.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid trong 90 ngày đầu (thu thuần theo từng cuộc hội thoại hoàn thành để hạ rào cản thử nghiệm và giữ hóa đơn minh bạch theo đúng số việc AI làm xong; từ quý 2 có thể xem xét thêm phí nền tối thiểu 1.500.000đ/tháng cho nhóm trung tâm nhỏ dưới 800 cuộc/tháng nhằm bảo vệ phần chi phí hạ tầng cố định 1.200.000đ/tháng).

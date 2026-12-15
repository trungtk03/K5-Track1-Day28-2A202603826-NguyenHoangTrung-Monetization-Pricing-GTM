# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ được phép trả lời trong phạm vi **bộ tài liệu chuẩn do trung tâm ký duyệt** (bảng học phí, lịch khai giảng, chính sách ưu đãi công bố — được khóa cứng trong ngữ cảnh 4.000 token cache) và bị chặn sinh các cam kết giảm giá/học bổng ngoài khung. Mọi câu hỏi vượt ngoài tài liệu, có dấu hiệu khiếu nại hoặc phụ huynh yêu cầu gặp người đều tự động kích hoạt chuyển tuyến sang tư vấn viên (hiện chiếm 30% tổng hội thoại, 900/3.000 cuộc/tháng theo báo cáo eval chạy thử). Ngoài ra, đội QA nội bộ đọc kiểm mẫu 5% hội thoại mỗi tháng (150 cuộc/trung tâm) để vá lỗi prompt; nếu phát hiện báo sai học phí hoặc lịch học, quản lý trung tâm có nút **tạm dừng AI tức thì (kill switch)** trong 1 phút để trả toàn bộ tin nhắn về tư vấn viên, kèm điều khoản SLA hoàn trừ 100% phí cho các cuộc hội thoại lỗi và khắc phục tài liệu/prompt trong vòng 4 giờ.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không — cam kết bằng văn bản trong Phụ lục Bảo vệ Dữ liệu (DPA) tuân thủ Nghị định 13/2023/NĐ-CP. Toàn bộ **tin nhắn tư vấn trên Zalo OA/fanpage, họ tên, số điện thoại phụ huynh, độ tuổi/trình độ học viên và bảng học phí nội bộ của trung tâm** chỉ được xử lý cho mục đích suy luận trả lời riêng cho chính trung tâm đó, hoàn toàn không đưa vào tập huấn luyện mô hình AI dùng chung. Hệ thống gọi API gói doanh nghiệp có điều khoản không lưu và không huấn luyện trên dữ liệu khách hàng; dữ liệu mỗi trung tâm được tách biệt theo mã định danh độc lập (`tenant_id`), mã hóa đường truyền TLS 1.3 và lưu trữ AES-256, che ẩn số điện thoại khi lấy mẫu QA nội bộ, và tự động xóa log theo chu kỳ trung tâm thiết lập (mặc định 90 ngày).

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử hội thoại gốc trên **Zalo OA và fanpage Facebook** luôn nằm trên tài khoản chính chủ của trung tâm, đồng thời thông tin phụ huynh và lịch học thử đã được đồng bộ thời gian thực về **CRM EduManager** của trung tâm nên trung tâm không bao giờ bị khóa dữ liệu. Chủ trung tâm có sẵn chức năng **tự xuất toàn bộ dữ liệu (self-serve export)** bất kỳ lúc nào ở định dạng mở `CSV/JSON` (gồm lịch sử hội thoại, danh sách lead, lịch học thử và bộ tài liệu tư vấn đã chuẩn hóa). Trong hợp đồng dịch vụ, trường hợp startup ngừng hoạt động hoặc hai bên chấm dứt hợp tác, startup cam kết thông báo trước tối thiểu **30 ngày**, hỗ trợ bàn giao trọn bộ dữ liệu, ngắt webhook để hộp thư Zalo OA/fanpage trả thẳng về nhân viên mà không gián đoạn tuyển sinh, và xóa vĩnh viễn dữ liệu trên máy chủ trong vòng 15 ngày kèm biên bản xác nhận.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Báo cáo chạy thử và eval theo khung Day 21: containment đạt 70% (2.100/3.000 cuộc tự hoàn thành), tách rõ 30% ca chuyển người (900 cuộc ca khó/đòi gặp người) và kịch bản kiểm tra lỗi nghiêm trọng báo sai học phí. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder và cố vấn pháp chế hoàn thiện Phụ lục Trách nhiệm, SLA hoàn phí hội thoại lỗi và DPA theo Nghị định 13/2023/NĐ-CP trước 22/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư AI và Product Manager hoàn thiện bộ cổng kiểm định trước khi mở rộng (containment ≥ 70%, 0 lỗi báo sai học phí) và nút tắt khẩn cấp (kill switch) trả luồng về tư vấn viên trong 1 phút trước 25/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File `ngay-28/3-cost-price.xlsx` (tab `cost`, `price`, `channel`): chi phí đủ 4 lớp 1.821đ/job hoàn thành, giá bán 5.800đ/cuộc, biên lãi gộp 68,6% (55,2% sau chia 30% EduManager), ngưỡng sống còn containment 54,9% (dư 15,1 điểm % so với eval 70%). |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Product Manager và Kỹ sư AI hoàn thiện dashboard theo dõi hàng ngày theo khung Day 27 (đèn báo sớm containment từng trung tâm, tỷ lệ retry > 10%, chi phí AI/hội thoại và tỷ lệ đặt lịch học thử) trước 30/12/2026. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 chỉ số bằng ngôn ngữ quỹ lương ca tối và doanh thu học phí cho chủ trung tâm (phác thảo cụ thể tại mục bên dưới). |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số cuộc hội thoại tư vấn AI tự xử lý xong | 2.100 cuộc (trong đó ~945 cuộc rơi vào 18h–23h và cuối tuần) | Chủ trung tâm nhìn thấy ngay khối lượng tin nhắn lặp lại ngoài giờ đã được gánh thay mà không cần tăng ca nhân viên. |
| Lịch học thử đặt qua trợ lý và doanh thu khóa học ước tính | 180 lịch học thử (~54 học viên đăng ký × 6.000.000đ = 324.000.000đ) | Gắn trực tiếp hoạt động của trợ lý với mục tiêu tuyển sinh và dòng tiền học phí hàng tháng của trung tâm. |
| Chi phí tiết kiệm so với duy trì 2 tư vấn viên trực ca tối | Tiết kiệm 5.820.000đ/tháng (12.180.000đ phí AI so với 18.000.000đ quỹ lương ca tối) | Chứng minh hiệu quả tài chính trực tiếp ngay trên túi tiền nhân sự mà chủ trung tâm ký duyệt mỗi tháng. |
| Thời gian phản hồi trung bình khung 18h–23h so với trực thủ công | Dưới 15 giây (so với 45 phút đến sáng hôm sau khi trực thủ công) | Giải quyết trực diện nỗi đau phụ huynh nhắn buổi tối chờ lâu bỏ sang trung tâm khác trước khi kịp hẹn lịch học thử. |

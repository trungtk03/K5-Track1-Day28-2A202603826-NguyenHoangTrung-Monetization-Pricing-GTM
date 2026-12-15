# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI đa kênh tự động trả lời tin nhắn trên Zalo OA và fanpage cho các trung tâm tiếng Anh. | Ngân sách phần mềm | Trưởng phòng Marketing hoặc phụ trách IT / công cụ số (hạn mức công cụ nhỏ) | Các công cụ chatbot kịch bản giá rẻ như Botcake miễn phí, Manychat (~39 USD/tháng ≈ 1 triệu đồng), Pancake vài trăm nghìn/tháng |
| Câu B · nhận một phần việc đang có người làm | Trợ lý AI trực tin nhắn tư vấn ca tối (18h–23h) và cuối tuần trên Zalo OA, fanpage — tự trả lời học phí, lịch khai giảng, hướng dẫn kiểm tra trình độ và đặt lịch học thử thay phần việc trực tin nhắn lặp lại của tư vấn viên. | Ngân sách nhân sự | Giám đốc trung tâm / Chủ trung tâm tiếng Anh (người trực tiếp ký bảng lương ca trực tuyển sinh) | Quỹ lương 2 tư vấn viên ca tối & cuối tuần (18.000.000đ/tháng) và lượng phụ huynh nhắn ngoài giờ bị bỏ sót sang sáng hôm sau |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Chọn Câu B để đi vào **ngân sách nhân sự** ca tối và cuối tuần (trung tâm đang chi đều đặn 18.000.000đ/tháng cho 2 tư vấn viên trực tin nhắn), do **Giám đốc / Chủ trung tâm** trực tiếp quyết định thay vì bị đẩy vào **ngân sách phần mềm** chỉ vài trăm nghìn đến 1 triệu đồng/tháng khi bị so với công cụ chatbot kịch bản như Manychat hay Botcake. Khi neo vào quỹ lương 18.000.000đ/tháng, mức chi ~12,18 triệu đồng/tháng cho trợ lý AI được nhìn như giải pháp cắt giảm ngay gần 1/3 chi phí trực ngoài giờ và không để rơi khách nhắn lúc 18h–23h, nên người giữ tiền dễ duyệt chi hơn hẳn.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trực và trả lời tin nhắn tư vấn tuyển sinh lặp lại (học phí, lịch khai giảng, kiểm tra trình độ đầu vào, đặt lịch học thử) trên Zalo OA và fanpage Facebook, tập trung vào khung 18h–23h và cuối tuần. |
| 2. Hôm nay ai làm | 2 tư vấn viên tuyển sinh ca tối và cuối tuần của trung tâm tiếng Anh trả lời thủ công từng tin nhắn của phụ huynh/học viên. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Trung tâm trả cứng **18.000.000đ/tháng** (2 người × 9.000.000đ/người/tháng) để xử lý khoảng **3.000 cuộc hội thoại/tháng** (45% = 1.350 cuộc rơi vào 18h–23h và cuối tuần); ngoài giờ công trực ca tối, trung tâm còn mất cơ hội tuyển sinh khi trả lời chậm buổi tối (mỗi khóa học trị giá 6.000.000đ, tỷ lệ học thử → đăng ký 30%). |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm / Chủ trung tâm tiếng Anh (người phê duyệt định biên nhân sự tuyển sinh và bảng lương hàng tháng). |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi chuẩn về bảng học phí, lộ trình khóa học, lịch khai giảng và chính sách ưu đãi công bố | Sản phẩm nhận | Lấy từ tài liệu chuẩn đã duyệt của trung tâm (cache trong prompt); tự động cập nhật khi trung tâm đổi lịch. |
| Gửi hướng dẫn/link kiểm tra trình độ đầu vào và đặt lịch học thử (thu thập tên, tuổi/trình độ, SĐT, khung giờ) | Sản phẩm nhận | Ghi nhận đầy đủ thông tin đặt lịch vào hệ thống/CRM EduManager để trung tâm xác nhận buổi học thử. |
| Tóm tắt nhu cầu và phân loại mức độ ưu tiên trước khi chuyển tuyến ca khó | Sản phẩm nhận | Gửi kèm bản tóm tắt 3 dòng khi chuyển sang tư vấn viên để phụ huynh không phải kể lại từ đầu. |
| Tư vấn lộ trình học cá nhân hóa cho ca đặc thù (học viên mất gốc sâu, trẻ có nhu cầu đặc biệt, mục tiêu thi gấp) | Vẫn để người | Đòi hỏi đánh giá sư phạm và thấu cảm trực tiếp; AI tự động chuyển tuyến cho tư vấn viên. |
| Đàm phán học bổng/ưu đãi ngoài khung, xử lý khiếu nại và gọi điện chốt đóng học phí sau buổi học thử | Vẫn để người | Cần thẩm quyền của tư vấn viên/quản lý trung tâm; tuyệt đối không để AI tự cam kết giảm giá. |
| Các cuộc hội thoại mà phụ huynh chủ động yêu cầu gặp trực tiếp tư vấn viên người thật | Vẫn để người | Chuyển ngay lập tức trong 1 lượt khi phát hiện ý định muốn nói chuyện với người (nằm trong nhóm 30% chuyển người). |

## Định nghĩa một job

- Một job là: Một cuộc hội thoại tư vấn hoàn thành trên Zalo OA hoặc fanpage, trong đó trợ lý AI cung cấp đủ thông tin (học phí, lịch khai giảng, hướng dẫn kiểm tra trình độ hoặc ghi nhận xong lịch học thử) và trong vòng 24 giờ sau câu trả lời cuối của AI, phụ huynh không yêu cầu gặp người, không kích hoạt chuyển tuyến cho tư vấn viên và không nhắn lặp lại cùng câu hỏi chưa được giải quyết.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Chủ trung tâm nhìn thấy rõ mỗi cuộc hội thoại hoàn thành thay thế trực tiếp một phiên trực tin nhắn lặp lại của nhân viên ca tối, giữ được phụ huynh nhắn lúc 18h–23h mà không phải trả tiền cho những cuộc AI trả lời không xong. |
| Đếm tự động được không? Đếm bằng gì? | Có. Hệ thống log Zalo OA/fanpage đếm tự động theo mã `conversation_id` có trạng thái `resolved_by_ai = true` khi thỏa mãn 3 cờ máy đọc được: không có sự kiện `handoff_to_human`, không phát hiện ý định yêu cầu gặp người, và không có tin nhắn hỏi lại cùng chủ đề trong 24 giờ sau lượt trả lời cuối của AI. |
| Viết thành câu chặt được không? | Có. Tiêu chí đóng phiên kèm cửa sổ 24 giờ tương đồng chuẩn đếm resolution của Intercom Fin, tách rạch ròi 2.100 cuộc AI hoàn thành (70%) khỏi 900 cuộc chuyển người (30%) để hai bên đối soát minh bạch trên bảng log cuối tháng. |

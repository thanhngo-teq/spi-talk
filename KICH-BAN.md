# Thế giới đang tiến về Software Factory, còn chúng ta đang làm gì?

**Bài chia sẻ của một dev backend làm dự án outsource · 22 phút và 5 phút trao đổi**

## Luận điểm

Một dev có thể học từ cách xây Software Factory dù chỉ nắm một phần quy trình. Mình chọn công việc lặp lại, thiết kế harness quanh nguồn dữ liệu và quyền đang có, rồi giữ một vài tình huống để đánh giá mỗi lần thay đổi. Daily kể cách mình chọn nguồn dùng chung. Fiji cho thấy cách làm ấy giúp ích gì khi thực hiện công việc.

## Nhịp nói

| Slide | Thời gian | Câu chuyển chính |
|---|---|---|
| 1–3 | 3 phút | “Agent đã đi từ trả lời prompt đến thực hiện công việc trong một hệ thống. Chúng ta đang ở lớp nào?” |
| 4–6 | 3 phút | “Giả sử token miễn phí, AI có biết điều khách vừa chốt trong một cuộc họp mình không dự? Có thể cấp cho nó quyền release mình chưa có?” |
| 7–9 | 3 phút | “Mình tự làm được ba việc. Xây harness cho một đầu việc, viết một eval nhỏ và tích lũy công cụ cho lần sau.” |
| 10–15 | 6 phút | “Muốn biết xây công cụ gì, hãy bắt đầu từ một ngày đi làm. Việc đầu tiên của mình thường là tìm xem mình phải làm gì.” |
| 16–19 | 6 phút | “Daily cho biết việc cần làm. Vào dự án, mình còn phải tìm đúng dữ liệu, đúng màn hình và đúng cấu hình.” |
| 20 | 1 phút | “Nếu hôm nay cả đội cùng chọn một việc lặp lại, ngày mai mình muốn dùng lại phần nào?” |

## Câu chuyện Daily

1. Mở chat JP, trao đổi nội bộ, Backlog và PR. Một người phải tự ráp các nguồn để biết việc mới, ưu tiên, hạn và ai đang chờ ai.
2. Mong muốn ban đầu là một nơi quản lý tập trung, tự tổng hợp lúc 08:05. Dữ liệu thay đổi suốt ngày, nên mỗi buổi sáng cần thấy cả phần còn dở.
3. Vẽ ý tưởng đầu tiên. Lưu sự kiện vào DB local rồi để AI tự đọc, nối và quyết định. Nêu rõ đây là mô hình ban đầu. Phần thử nghiệm có dùng SQLite, chưa có căn cứ nói hệ thống từng đọc lại toàn bộ kho mỗi sáng.
4. Câu hỏi buộc mình đổi ý là “Nếu AI hiểu sai hôm nay, ngày mai nó sẽ đọc lại sự thật từ đâu?”. Đọc lại hết thì tốn token, rút gọn mạnh dễ mất điều kiện. Duy trì trạng thái độc lập dễ lệch với nơi team cùng làm việc.
5. Chọn Backlog làm nơi lưu quyết định chung. AI so tin mới với ticket, tìm thiếu sót, đề xuất câu cập nhật kèm link. Dev chốt, tự cập nhật hoặc cho phép ghi sau khi duyệt. Lịch sáng đọc lại Backlog và kiểm tra thay đổi mới. Local vẫn giữ mốc, bản tin và trạng thái đọc.
6. Demo một phản hồi chỉ chốt mã, chưa có URL. Hỏi khán giả xem có thể đóng việc chưa. Đáp án là giữ đúng một việc mẹ, hiện điểm chờ URL và tách yêu cầu khác chưa có ticket.

## Ba demo Fiji

| Bài toán | Cách hiện thực | Tương tác và kết luận |
|---|---|---|
| Katayanagi | So từng đường trả lời với preset kỳ vọng trong sheet và bộ lọc cấu hình. | Chọn dòng 19 rồi 59. Thử nhóm ba dòng. Bật lỗi giả lập. Đếm đủ 80 preset vẫn có thể thiếu một đường. 200 là số đường nghiệp vụ, chưa phải 200 lượt UI. |
| Nisho | Prompt chọn kịch bản, script dựng trạng thái, xác minh plan và điểm dừng. | Bấm tiếp để diễn lại các bước và dừng ở màn xác nhận. Nêu rõ chạy thật tạo nháp DEV. |
| Greentea | Từ góc nhìn Dev BE chưa quen UI, lưu bản đồ đường đi và dấu hiệu nhận diện đúng field. | Bấm tiếp tới age1. Đối chiếu F17. UI đã đúng, cần rà file import trước khi nhập lại. |

Bản chiếu chạy ngoại tuyến. Các demo diễn giải thao tác đã ghi nhận, không mở dịch vụ thật. Phím N hiển thị lời thoại trên cùng màn hình. Mở khi tập. Nếu thiếu thời gian, bỏ phần mô phỏng lỗi ở slide 17 và kể slide 13–14 như một câu chuyện liên tục.

## Nguồn tham khảo

- [AI Software Factory · Đặng Quốc Phong](https://software-factory.qphong.dev/#/1) cho cách chia lớp và nhịp mở ý.
- [Stripe Engineering · Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) cho ví dụ hạ tầng dev, công cụ và CI tích hợp với agent.

“Thế giới đang tiến về SF” là câu hỏi mở về xu hướng. Token vô hạn là giả định để thảo luận. Quyền truy cập, ngân sách và mức tập trung dữ liệu thay đổi theo từng công ty và dự án.

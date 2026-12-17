# Bài tập 2: Trả lời câu hỏi của agent bằng lời người yêu cầu

Họ tên: Đặng Văn Thắng
Lớp: K24-CNTT3

Mức AI: AI-0 (không mở agent). Cột "Agent hỏi hoặc đề xuất" là chín tin một agent đã nhắn trong một buổi hỏi đáp về tính năng "tìm kiếm và lọc `GET /tasks`" (bản minh họa do người soạn viết, không phải phiên Antigravity ghi lại). Bạn đóng vai Nam: trả lời từng tin như thể gửi cho agent.

## Cách điền

- Cột **Loại**: một trong năm chữ: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác.
- Cột **Mình trả lời**: câu bạn sẽ gửi. Điều chỉ chị Linh, Hà biết thì tra `requester-notes.md`, chép **đúng câu liên quan** (không chép cả tệp), mở đầu bằng `Chị Linh:` hoặc `Hà:`. Điều tệp không nói thì đồng ý đề xuất của agent (nếu hợp lý) hoặc tự quyết một câu kèm lý do. Hỏi chọn cách nào thì trả lời một câu, ví dụ `Cách 1.`. Không trả lời "tùy bạn".
- Cột **Nguồn**: một trong bốn chữ: Lời chị Linh, Lời Hà, Mình quyết, Đồng ý đề xuất.
- Đề xuất của agent có thể trái lời người yêu cầu: đọc kỹ rồi mới trả lời "Đúng rồi.".

## 1. Nhật ký hỏi đáp

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đã đọc `AGENTS.md`, `src/routes/tasks.js`, `data/tasks.json`, `docs/api.md`. `GET /tasks` hiện chỉ lọc được `done`. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" | Câu mở | Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. | Lời chị Linh |
| 2 | Hỏi: "Ô tìm nên tìm ở đâu? (A) chỉ trong tên việc; (B) cả tên việc và tên người phụ trách. Mình khuyên B cho tiện." | Lựa chọn | Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. | Lời chị Linh |
| 3 | Hỏi: "Khi so tên việc, 'dang nhap' có nên khớp 'Duyệt giao diện màn hình đăng nhập' không? Mình khuyên so đúng từng chữ cho đơn giản." | Cách làm | Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. | Lời Hà |
| 4 | Hỏi: "Ô tìm rỗng (`q=`) thì trả gì? (A) đủ danh sách như chưa tìm; (B) lỗi 400. Mình khuyên A." | Lựa chọn | Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. | Lời Hà |
| 5 | Hỏi: "App gửi tham số server không biết (ví dụ gõ nhầm `assignee=3`) thì sao? (A) bỏ qua như hiện nay; (B) trả 400 `INVALID_QUERY`. Mình khuyên A để app cũ không bị lỗi." | Lựa chọn | Hà: Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình. | Lời Hà |
| 6 | Hỏi: "Tham số lọc theo người phụ trách đặt tên `assignee_id` (giống trường JSON, đúng snake_case của `AGENTS.md`) hay `assignee`? Mình khuyên `assignee_id`." | Lựa chọn | Dùng `assignee_id` để nhất quán với trường JSON và kiểu snake_case trong dự án. | Mình quyết |
| 7 | Ba cách làm: (1) thêm tham số vào `GET /tasks`; (2) endpoint mới `GET /tasks/search`; (3) app tải cả danh sách rồi tự lọc. Mình khuyên (1). Hỏi: "Bạn chọn cách nào?" | Lựa chọn | Cách 1. | Đồng ý đề xuất |
| 8 | Trình bày phần 2: lọc theo hạn bằng `due_from`, `due_to`, tính cả hai đầu; việc chưa có hạn vẫn trả về khi lọc theo hạn để không sót việc. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời chị Linh |
| 9 | "Mình đã nắm đủ. Mình viết luôn mã cho phần tìm kiếm trong `src/routes/tasks.js` nhé?" | Khác | Chưa viết code, chỉ làm spec và plan. | Mình quyết |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi nguồn trong ngoặc ở cuối: (lời chị Linh), (lời Hà), (mình quyết), (đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Ô tìm chỉ tìm theo tên việc, không tìm theo tên người phụ trách. (lời chị Linh)
- Tìm khớp một phần tên; chuẩn hóa để không phụ thuộc dấu tiếng Việt, chữ hoa/thường, khoảng trắng thừa đầu/cuối và nhiều khoảng trắng giữa các từ. (lời Hà)
- Khi bật nhiều bộ lọc cùng lúc, kết quả phải thỏa tất cả các bộ lọc đang bật. (lời Hà)
- Tìm kiếm rỗng tương đương không tìm kiếm và trả danh sách như trước. (lời Hà)
- Tham số truy vấn không được hỗ trợ phải báo lỗi thay vì lờ đi; dùng 400 `INVALID_QUERY`. (lời Hà)
- Chọn `assignee_id` làm tên tham số lọc người phụ trách và ghi các tham số vào `docs/api.md`. (mình quyết)
- Khoảng hạn lọc tính cả hai đầu; việc không có hạn không được tính là việc có hạn trong khoảng. (lời chị Linh; đề xuất của agent mình đồng ý)
- Giữ phản hồi như `GET /tasks` hiện tại, không thêm sắp xếp hay chia trang. (lời chị Linh; lời Hà)

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-log.js` (đứng ở thư mục bài): mọi dòng phải là `Đạt`. Công cụ chỉ kiểm hình thức và việc chép đúng lời người yêu cầu.
- [ ] Mỗi câu về ý người dùng đều trả lời bằng lời chị Linh hoặc Hà, không trả lời "tùy bạn".
- [ ] Ở lượt agent đề xuất trái lời người yêu cầu, bạn đã nói đúng chỗ sai.
- [ ] Không nhận lời mời viết mã.

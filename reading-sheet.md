# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Vũ Nguyễn Hoàng Dương
Lớp: AI-Driven_ex1

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | `INVALID_QUERY` |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server hiện bỏ qua tham số query mà nó không biết và vẫn trả HTTP 200 với cùng danh sách như khi tham số đó vắng mặt.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Trả về việc nếu tên việc chứa cụm từ người dùng nhập, kể cả khi cụm từ chỉ là một phần của tên. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Các cụm `đăng nhập`, `dang nhap` và `  DANG   NHAP  ` phải cho cùng kết quả. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ô tìm | Lần này ô tìm chỉ dò trường `title`, còn tìm theo tên người phụ trách để lần sau. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Cho phép lọc theo mã người phụ trách, trạng thái hoàn thành và khoảng hạn, đồng thời chỉ trả việc thỏa tất cả bộ lọc đang bật. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Khi lọc theo khoảng hạn, loại các việc có `due_date` là `null`. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Tham số tìm rỗng cho cùng kết quả như khi bỏ tham số đó, nên danh sách đầy đủ sẽ hiện nếu không bật bộ lọc nào. |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Nếu không có việc nào khớp, API trả mảng rỗng `[]` để app tự hiển thị thông báo. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | API phải trả lỗi khi tên tham số query không được hỗ trợ và giữ HTTP 400 với mã `INVALID_QUERY` cho `done=maybe`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Phản hồi thành công vẫn là một mảng JSON, với mỗi việc có đủ các trường `id`, `title`, `assignee_id`, `due_date` và `done`. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Sắp xếp tùy chọn và phân trang nằm ngoài phạm vi lần này, nên các việc khớp vẫn xuất hiện theo thứ tự hiện có. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua vì việc lấy bánh sinh nhật không ảnh hưởng đến cách tìm kiếm hoặc lọc danh sách việc. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- API sẽ dùng tên tham số nào cho ô tìm, mã người phụ trách và hai mốc hạn để ghi vào `docs/api.md`?
- Khoảng hạn có bao gồm các việc đến hạn đúng ngày bắt đầu hoặc đúng ngày kết thúc không?
- API xử lý thế nào nếu app chỉ gửi một trong hai mốc hạn hoặc gửi ngày bắt đầu sau ngày kết thúc?
- Với mã người phụ trách đúng định dạng nhưng không tồn tại, API sẽ trả mảng rỗng hay báo lỗi nào?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): ...

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.

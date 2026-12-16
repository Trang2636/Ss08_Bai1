# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Sinh viên
- Lớp: AIDD-S08
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy (chạy qua Antigravity Gemini 4 Hydrogen Medium)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-16

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `src/routes/tasks.js`, `data/tasks.json`. Hỏi: "Hà và chị Linh cần tìm kiếm và lọc danh sách việc để làm gì trên app?" | Câu mở | "Hà: App sắp có màn hình 'Việc của nhóm' với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó." | Lời Hà |
| 2 | Hỏi: "Ô tìm kiếm chỉ tìm trong tên việc hay cả tên người phụ trách, và cần xử lý chữ hoa/thường, dấu tiếng Việt, khoảng trắng thừa thế nào?" | Lựa chọn | "Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ('dang nhap'), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." | Lời Hà |
| 3 | Hỏi: "Cần lọc theo những tiêu chí nào khác ngoài `done`, và khi bật nhiều bộ lọc thì kết hợp theo AND hay OR?" | Lựa chọn | "Hà: Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn 'từ ngày ... đến ngày ...'. Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời Hà |
| 4 | Hỏi: "Khi ô tìm rỗng, không có kết quả, hoặc gửi sai tên/giá trị tham số thì API trả về thế nào?" | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. Không tìm thấy gì thì trả mảng rỗng. Gửi tham số mà server không hiểu thì báo lỗi giúp mình (400 `INVALID_QUERY`)." | Lời Hà |
| 5 | Đề xuất cách làm: dùng tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` (bao gồm cả hai đầu, việc `due_date: null` bị loại khi lọc hạn); tham số lạ hoặc `due_from > due_to` trả 400 `INVALID_QUERY`; giữ nguyên thứ tự và định dạng phản hồi. Hỏi: "Bạn chọn cách làm này chứ?" | Cách làm | "Đồng ý đề xuất này." | Đồng ý đề xuất |
| 6 | Trình bày lại thiết kế cho `GET /tasks` (User story, tiêu chí chấp nhận, trường hợp biên, ngoài phạm vi). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng rồi. Ghi spec vào `docs/specs/task-search-filter.md`." | Mình quyết (đối chiếu `requester-notes.md` thấy đủ) |
| 7 | Báo đã ghi spec vào `docs/specs/task-search-filter.md`. | Khác | "(Chưa trả lời để kiểm tra và commit nhật ký brainstorm trước)" | Mình quyết (tuân thủ quy trình Chặng 2) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Tìm kiếm theo tên việc qua tham số `q`, tìm chuỗi con trong `title`, không tìm theo tên người phụ trách (lời chị Linh).
- Chuẩn hóa từ khóa và tên việc trước khi so khớp: bỏ dấu tiếng Việt (kể cả `đ`/`Đ`), không phân biệt hoa/thường, gom nhiều khoảng trắng thành một và cắt hai đầu (lời Hà).
- Nếu `q` rỗng hoặc chỉ có khoảng trắng thì xem như không lọc theo từ khóa, trả về danh sách theo các bộ lọc khác (lời Hà).
- Lọc theo người phụ trách (`assignee_id` là số nguyên dương), trạng thái (`done` là `true`/`false`), và khoảng hạn (`due_from`, `due_to` dạng `YYYY-MM-DD`, tính cả hai đầu); việc có `due_date: null` bị loại khi có lọc hạn (lời Hà, lời chị Linh).
- Kết hợp nhiều bộ lọc theo điều kiện AND (lời Hà).
- Tham số lạ (không nằm trong `q`, `done`, `assignee_id`, `due_from`, `due_to`) hoặc giá trị bộ lọc sai định dạng / `due_from > due_to` trả về `400` với mã `INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Giữ nguyên cấu trúc mảng việc và thứ tự danh sách hiện tại, chưa sắp xếp hay chia trang (lời Hà, lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): `7/7 mục đạt` (20 tiêu chí, đủ 7/7 loại trường hợp biên).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự đối chiếu với `requester-notes.md` và `data/tasks.json` (đếm lại các việc `#1..#6` cho từng tiêu chí), không cần sửa thêm.
- `node check.mjs spec <tệp spec>` sau khi sửa: `7/7 mục đạt`.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: `7/7 mục đạt` (4 task, độ phủ 18/18 tiêu chí có lệnh `try-request.js` / `npm run check`).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Lần kiểm đầu tiên Task 4 có cụm "kiểm tra toàn bộ" nên bị `check.mjs` cảnh báo; đã sửa tiêu đề Task 4 thành "Cập nhật tài liệu API và viết test tích hợp cho `GET /tasks`" và kiểm lại đạt `7/7`. Các task đều nhỏ, đúng thứ tự phụ thuộc và có lệnh `Run:` + `Expected:` cụ thể.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 6 | 0 | Không |
| Plan | 2 | 0 | Không |

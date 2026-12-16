# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Sinh viên
- Lớp: AIDD-S08
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): `Kết quả: 11/18 mục đạt.`
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): `Kết quả: 18/18 mục đạt.`

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu; cho chọn xếp theo tên nữa" | `sed -n 7p docs/specs/sort-tasks.md` và `cat ../linh-request.txt` |
| `docs/specs/sort-tasks.md` dòng 14-15 (Tiêu chí 4, 5 mặc định và `npm run check`) | Mã | Giữ | Hành vi mặc định không gửi `sort` trả `#1..#6` và yêu cầu giữ nguyên phần cũ khớp `handleListTasks` và `AGENTS.md` | `node scripts/try-request.js GET /tasks` -> HTTP 200, id `1..6` |
| `docs/specs/sort-tasks.md` dòng 11-12 (Tiêu chí 1, 2 `due_date`, `-due_date`) | Dữ liệu | Sửa | Bỏ sót việc `#4` có `due_date: null`; cần ghi rõ `#4` đứng cuối trong cả hai chiều (chờ chị Linh duyệt) | `cat data/tasks.json` -> việc `#4` có `"due_date": null` |
| `docs/specs/sort-tasks.md` dòng 13 (Tiêu chí 3 `sort=title`) | Dữ liệu | Sửa | Ghi `#2,#1,#3,#5,#6,#4` đẩy `Đặt phòng họp tầng 3` xuống sau `Viết...`; theo tiếng Việt `Đ` đứng sau `D` trước `G` (`#2,#1,#4,#3,#5,#6`) | `cat data/tasks.json` -> 6 title gồm `#4` bắt đầu bằng `Đ` |
| `docs/specs/sort-tasks.md` dòng 10-15 (thiếu `-title`, `done=false`, và lỗi `INVALID_QUERY`) | Yêu cầu | Sửa | `agent-session.txt` có lời Hà về dấu trừ xếp ngược, gọi kèm `done=false`, và báo lỗi như `done=maybe` nhưng spec thiếu | `git grep -n "INVALID_QUERY" src` -> `src/routes/tasks.js:11` trả 400 `INVALID_QUERY` |
| `docs/plans/sort-tasks.md` dòng 31, 35 (Task 1 `compareByDue`) | Đối chiếu | Sửa | Lệnh kiểm Task 1 lọc `.filter(x => x.due_date)` để né `#4` có `null`; nếu chạy trên đủ 6 việc `localeCompare` sẽ lỗi `null` | `sed -n 31,36p docs/plans/sort-tasks.md` -> lệnh chỉ lọc `x.due_date` khác null |
| `docs/plans/sort-tasks.md` dòng 43-59 (Task 2 quá to và Expected mơ hồ) | Đối chiếu | Sửa | Task 2 gộp cả `sort`, `compareByTitle` dùng so sánh chuỗi sai tiếng Việt, `docs/api.md`, và `Expected:` viết "chạy ổn là xong" | `grep -n "Expected:" docs/plans/sort-tasks.md` -> dòng 59 "chạy ổn là xong" |
| `docs/plans/sort-tasks.md` dòng 63-68 (Task 3 "Kiểm tra lại toàn bộ") | Đối chiếu | Loại bỏ | Không có lệnh `Run:` trong backtick, không có `Expected:`, viết "đảm bảo mọi thứ hoạt động đúng"; thay bằng Task 3, Task 4 cụ thể | `sed -n 63,68p docs/plans/sort-tasks.md` -> không có dòng `Run:` |

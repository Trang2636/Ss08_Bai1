# Spec: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

## User story

Là Hà (người phát triển app di động), mình muốn tìm kiếm theo tên việc và lọc danh sách việc theo người phụ trách, trạng thái, và khoảng hạn hoàn thành trên `GET /tasks`, để hiển thị đúng danh sách cho màn hình "Việc của nhóm".

## Tham số truy vấn

- `q`: chuỗi tìm kiếm trong `title` (không phân biệt hoa/thường, bỏ dấu tiếng Việt kể cả `đ`/`Đ`, gom khoảng trắng thừa). Nếu `q` rỗng hoặc chỉ toàn khoảng trắng thì bỏ qua bộ lọc `q`.
- `done`: `true` hoặc `false` (đã có).
- `assignee_id`: số nguyên dương (`parseId`).
- `due_from`, `due_to`: ngày hợp lệ dạng `YYYY-MM-DD` (`isValidDate`), lọc `due_date >= due_from` và `due_date <= due_to` (bao gồm cả hai đầu). Việc có `due_date: null` không khớp khi lọc theo hạn. Nếu có cả `due_from` và `due_to` thì phải thỏa `due_from <= due_to`.
- Tham số khác ngoài `{ q, done, assignee_id, due_from, due_to }` hoặc giá trị sai định dạng đều trả về `400 INVALID_QUERY`.
- Khi bật nhiều tham số cùng lúc, kết quả phải thỏa tất cả (AND). Giữ nguyên cấu trúc JSON và thứ tự danh sách hiện tại.

## Tiêu chí chấp nhận

1. Giữ nguyên hành vi mặc định không tham số: `node scripts/try-request.js GET "/tasks"` -> HTTP `200`, trả về đủ 6 việc `#1, #2, #3, #4, #5, #6`.
2. Tìm theo một phần tên việc (không phân biệt hoa/thường): `node scripts/try-request.js GET "/tasks?q=ANDROID"` -> HTTP `200`, trả về `#5`.
3. Tìm không dấu tiếng Việt: `node scripts/try-request.js GET "/tasks?q=dang nhap"` -> HTTP `200`, trả về `#1, #5`.
4. Tìm không dấu với chữ `đ`: `node scripts/try-request.js GET "/tasks?q=dat phong"` -> HTTP `200`, trả về `#4`.
5. Tìm có khoảng trắng thừa ở đầu, cuối và giữa các từ: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"` -> HTTP `200`, trả về `#1, #5`.
6. Tìm với tham số `q` rỗng: `node scripts/try-request.js GET "/tasks?q="` -> HTTP `200`, trả về đủ 6 việc `#1, #2, #3, #4, #5, #6`.
7. Tìm không có kết quả: `node scripts/try-request.js GET "/tasks?q=khong ton tai"` -> HTTP `200`, trả về `[]`.
8. Lọc theo người phụ trách `assignee_id`: `node scripts/try-request.js GET "/tasks?assignee_id=2"` -> HTTP `200`, trả về `#2, #3`.
9. Lọc theo khoảng hạn `due_from` và `due_to` (loại việc `due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"` -> HTTP `200`, trả về `#1, #2, #3, #5`.
10. Lọc chỉ với `due_from`: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` -> HTTP `200`, trả về `#3, #6`.
11. Lọc chỉ với `due_to`: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` -> HTTP `200`, trả về `#1, #2`.
12. Kết hợp nhiều bộ lọc (`q` không dấu + `done`): `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` -> HTTP `200`, trả về `#5`.
13. Kết hợp nhiều bộ lọc (`assignee_id` + `due_from` + `due_to` + `done`): `node scripts/try-request.js GET "/tasks?assignee_id=3&due_from=2026-12-08&due_to=2026-12-13&done=false"` -> HTTP `200`, trả về `#5`.
14. Kết hợp bộ lọc không có kết quả: `node scripts/try-request.js GET "/tasks?assignee_id=99"` -> HTTP `200`, trả về `[]`.
15. Đầu vào sai cho `done`: `node scripts/try-request.js GET "/tasks?done=maybe"` -> HTTP `400`, mã lỗi `INVALID_QUERY`.
16. Đầu vào sai hoặc rỗng cho `assignee_id`: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` -> HTTP `400`, mã lỗi `INVALID_QUERY`.
17. Đầu vào rỗng cho `assignee_id`: `node scripts/try-request.js GET "/tasks?assignee_id="` -> HTTP `400`, mã lỗi `INVALID_QUERY`.
18. Đầu vào sai cho ngày hoặc `due_from > due_to`: `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"` -> HTTP `400`, mã lỗi `INVALID_QUERY`.
19. Tham số lạ (không hỗ trợ): `node scripts/try-request.js GET "/tasks?sort=due_date"` -> HTTP `400`, mã lỗi `INVALID_QUERY`.
20. Giữ phần cũ chạy đúng: `npm run check` -> 0 lỗi kiểm tên, tất cả test qua (`6/6`).

## Ngoài phạm vi

- Tìm kiếm theo tên người phụ trách (chỉ tìm trong `title`, để lần sau theo lời chị Linh).
- Sắp xếp danh sách việc (`sort`) hoặc chia trang (`page`, `limit`).
- Thay đổi cấu trúc JSON của từng việc hoặc thêm trường mới trong phản hồi `GET /tasks`.
- Tìm kiếm gần đúng (fuzzy/typo) ngoài bỏ dấu tiếng Việt, bỏ hoa/thường và chuẩn hóa khoảng trắng.

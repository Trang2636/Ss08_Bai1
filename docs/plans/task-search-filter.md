Spec: docs/specs/task-search-filter.md

# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm trong `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`
- Create: `test/search-utils.test.js`

**Interfaces:**
- Consumes: không có
- Produces: `normalizeSearchText(text)` (chuẩn hóa chuỗi tìm kiếm: bỏ dấu tiếng Việt kể cả `đ`/`Đ`, chuyển chữ thường, gom khoảng trắng thừa)

**Các bước:**
1. Trong `src/utils/input.js`, thêm hàm `normalizeSearchText(text)`: nếu `typeof text !== 'string'` trả về `''`; chuẩn hóa Unicode NFD, xóa dấu tổ hợp, đổi `đ`/`Đ` thành `d`, `toLowerCase()`, `trim().replace(/\s+/g, ' ')`.
2. Export `normalizeSearchText` cùng các hàm hiện có trong `src/utils/input.js`.
3. Tạo `test/search-utils.test.js` kiểm tra các trường hợp: có dấu, không dấu, chữ `đ`, chữ hoa, khoảng trắng thừa, chuỗi rỗng.

Run: `node --test test/search-utils.test.js`
Expected: Tất cả test trong `test/search-utils.test.js` qua với `0` lỗi.

### Task 2: Tách hàm phân tích và kiểm tra hợp lệ tham số query cho `GET /tasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`normalizeSearchText`)
- Produces: `parseTaskListQuery(query)` (trả về `{ filters }` hoặc `{ error }` với thông báo lỗi `INVALID_QUERY`)

**Các bước:**
1. Định nghĩa tập khóa hợp lệ `ALLOWED_TASK_QUERY_KEYS = new Set(['q', 'done', 'assignee_id', 'due_from', 'due_to'])`.
2. Trong `parseTaskListQuery(query)`, kiểm tra mọi khóa trong `query.keys()`; nếu gặp khóa lạ thì trả về `{ error: 'Tham số truy vấn không được hỗ trợ.' }`.
3. Kiểm tra `done` bằng `parseFlag`, `assignee_id` bằng `parseId` (rỗng hoặc không nguyên dương -> lỗi), `due_from` và `due_to` bằng `isValidDate` (rỗng hoặc sai định dạng -> lỗi), và kiểm tra `due_from <= due_to` khi có cả hai.
4. Chuẩn hóa `q` bằng `normalizeSearchText(query.get('q') ?? '')` (chuỗi rỗng -> `null`).

Run: `node scripts/try-request.js GET "/tasks?done=maybe" ; node scripts/try-request.js GET "/tasks?assignee_id=abc" ; node scripts/try-request.js GET "/tasks?assignee_id=" ; node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10" ; node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: Cả 5 lệnh đều trả về HTTP `400` với `"code": "INVALID_QUERY"`.

### Task 3: Áp dụng tìm kiếm và lọc kết hợp AND trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`normalizeSearchText`), Task 2 (`parseTaskListQuery`)
- Produces: `handleListTasks(req, res, params, query)` hỗ trợ `q`, `done`, `assignee_id`, `due_from`, `due_to`

**Các bước:**
1. Trong `handleListTasks`, gọi `parseTaskListQuery(query)`; nếu có `error` thì gọi `sendError(res, 400, 'INVALID_QUERY', error)`.
2. Lọc mảng `readTasks()` theo thứ tự giữ nguyên:
   - Nếu có `q`: giữ việc có `normalizeSearchText(t.title).includes(q)`.
   - Nếu có `done`: giữ `t.done === done`.
   - Nếu có `assignee_id`: giữ `t.assignee_id === assigneeId`.
   - Nếu có `due_from`: giữ `t.due_date !== null && t.due_date >= dueFrom`.
   - Nếu có `due_to`: giữ `t.due_date !== null && t.due_date <= dueTo`.
3. Trả về `sendJson(res, 200, tasks)`.

Run: `node scripts/try-request.js GET "/tasks?q=ANDROID" ; node scripts/try-request.js GET "/tasks?q=dang nhap" ; node scripts/try-request.js GET "/tasks?q=dat phong" ; node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20" ; node scripts/try-request.js GET "/tasks?q=" ; node scripts/try-request.js GET "/tasks?q=khong ton tai" ; node scripts/try-request.js GET "/tasks?assignee_id=2" ; node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14" ; node scripts/try-request.js GET "/tasks?due_from=2026-12-14" ; node scripts/try-request.js GET "/tasks?due_to=2026-12-10" ; node scripts/try-request.js GET "/tasks?q=dang nhap&done=false" ; node scripts/try-request.js GET "/tasks?assignee_id=3&due_from=2026-12-08&due_to=2026-12-13&done=false" ; node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: Lần lượt trả về HTTP `200` với các việc: `#5`; `#1, #5`; `#4`; `#1, #5`; `#1, #2, #3, #4, #5, #6`; `[]`; `#2, #3`; `#1, #2, #3, #5`; `#3, #6`; `#1, #2`; `#5`; `#5`; `[]`.

### Task 4: Cập nhật tài liệu API và viết test tích hợp cho `GET /tasks`

**Files:**
- Modify: `docs/api.md`
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: Task 3 (`handleListTasks`)
- Produces: Tài liệu `docs/api.md` cập nhật và bộ test `test/tasks-search-filter.test.js`

**Các bước:**
1. Cập nhật dòng `GET /tasks` trong `docs/api.md` để ghi rõ các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`.
2. Tạo `test/tasks-search-filter.test.js` dùng `startApp` kiểm tra các trường hợp tìm kiếm, lọc đơn, lọc kết hợp và lỗi `400 INVALID_QUERY`.
3. Dừng để người giao việc đọc diff trước khi commit.

Run: `npm run check ; node scripts/try-request.js GET "/tasks"`
Expected: `npm run check` báo `0` lỗi kiểm tên và tất cả test qua (gồm `6` test có sẵn và test mới); `GET /tasks` trả về HTTP `200` với đủ 6 việc `#1, #2, #3, #4, #5, #6`.

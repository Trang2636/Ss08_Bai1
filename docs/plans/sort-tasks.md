# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), xử lý `due_date: null`, kết hợp được với `done`, và báo `400 INVALID_QUERY` khi `sort` sai.

**Architecture:** Thêm `src/utils/sort.js` chứa các hàm so sánh `compareByDue` và `compareByTitle`; `handleListTasks` kiểm tra `sort`, lọc `done` (nếu có) rồi xếp bản sao mảng trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn `compareByDue` (kèm xử lý `due_date: null`)

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: không có
- Produces: `compareByDue(a, b, desc = false) -> number`: âm nếu `a` đứng trước `b`; `due_date: null` luôn đứng cuối kể cả khi `desc = true`; trùng hạn thì xếp theo `a.id - b.id`.

- [ ] **Step 1: Viết `compareByDue(a, b, desc = false)` trong `src/utils/sort.js`**

Xử lý `a.due_date === null` và `b.due_date === null` trước khi gọi `localeCompare`, tránh lỗi đọc `localeCompare` trên `null`.

- [ ] **Step 2: Kiểm bằng lệnh trên đủ 6 việc (kể cả `#4` có `due_date: null`)**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = [...require('./data/tasks.json')]; console.log(t.sort((a,b)=>compareByDue(a,b,false)).map(x=>x.id).join(',')); console.log([...require('./data/tasks.json')].sort((a,b)=>compareByDue(a,b,true)).map(x=>x.id).join(','))"`
Expected: Dòng 1 in `1,2,5,3,6,4`; dòng 2 in `6,3,5,2,1,4`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Hàm so sánh theo tên tiếng Việt `compareByTitle`

**Files:**
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: Task 1 (`src/utils/sort.js`)
- Produces: `compareByTitle(a, b, desc = false) -> number`: so khớp `title` theo bảng chữ cái tiếng Việt (`localeCompare(..., 'vi')`), đảo dấu khi `desc = true`, trùng tên thì xếp theo `a.id - b.id`.

- [ ] **Step 1: Thêm `compareByTitle(a, b, desc = false)` vào `src/utils/sort.js` và export cùng `compareByDue`**

- [ ] **Step 2: Kiểm bằng lệnh trên đủ 6 việc**

Run: `node -e "const { compareByTitle } = require('./src/utils/sort'); const t = [...require('./data/tasks.json')]; console.log(t.sort((a,b)=>compareByTitle(a,b,false)).map(x=>x.id).join(',')); console.log([...require('./data/tasks.json')].sort((a,b)=>compareByTitle(a,b,true)).map(x=>x.id).join(','))"`
Expected: Dòng 1 in `2,1,4,3,5,6`; dòng 2 in `6,5,3,4,1,2`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 3: Tích hợp `sort` vào `handleListTasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Task 1 (`compareByDue`), Task 2 (`compareByTitle`)
- Produces: `GET /tasks?sort=...` hỗ trợ `due_date`, `-due_date`, `title`, `-title`, kết hợp `done`, và trả `400 INVALID_QUERY` khi `sort` rỗng hoặc ngoài danh sách cho phép.

- [ ] **Step 1: Trong `handleListTasks`, kiểm tra `query.has('sort')` với tập hợp lệ `{ due_date, -due_date, title, -title }`; nếu không hợp lệ gọi `sendError(res, 400, 'INVALID_QUERY', ...)`**
- [ ] **Step 2: Sau khi lọc `done` (nếu có), sắp xếp bản sao mảng `tasks` bằng `compareByDue` hoặc `compareByTitle` theo giá trị `sort`**
- [ ] **Step 3: Cập nhật dòng `GET /tasks` trong `docs/api.md` ghi rõ tham số `sort`**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date" ; node scripts/try-request.js GET "/tasks?sort=-due_date" ; node scripts/try-request.js GET "/tasks?sort=title" ; node scripts/try-request.js GET "/tasks?sort=-title" ; node scripts/try-request.js GET "/tasks?done=false&sort=due_date" ; node scripts/try-request.js GET "/tasks?sort=priority" ; node scripts/try-request.js GET "/tasks?sort="`
Expected: 5 lệnh đầu trả HTTP `200` với thứ tự lần lượt `#1, #2, #5, #3, #6, #4`; `#6, #3, #5, #2, #1, #4`; `#2, #1, #4, #3, #5, #6`; `#6, #5, #3, #4, #1, #2`; `#2, #5, #3, #6, #4`. 2 lệnh cuối trả HTTP `400` với `"code": "INVALID_QUERY"`.

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

### Task 4: Viết test tích hợp cho sắp xếp và chạy kiểm tra hồi quy

**Files:**
- Create: `test/tasks-sort.test.js`

**Interfaces:**
- Consumes: Task 3 (`handleListTasks` đã hỗ trợ `sort`)
- Produces: `test/tasks-sort.test.js` kiểm tra đủ các trường hợp `due_date`, `-due_date`, `title`, `-title`, kết hợp `done=false`, mặc định không `sort`, và `400 INVALID_QUERY`.

- [ ] **Step 1: Tạo `test/tasks-sort.test.js` dùng `startApp` kiểm tra các tiêu chí từ 1 đến 8 trong spec**
- [ ] **Step 2: Chạy `npm run check` và `GET /tasks` mặc định**

Run: `npm run check ; node scripts/try-request.js GET /tasks`
Expected: `npm run check` in `Kiểm tên: 0 lỗi.` và tất cả test qua (gồm `6` test cũ và test mới); `GET /tasks` trả HTTP `200` với thứ tự `#1, #2, #3, #4, #5, #6`.

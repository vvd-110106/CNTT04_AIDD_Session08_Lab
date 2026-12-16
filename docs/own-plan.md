# Plan tự viết: tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Viết hàm chuẩn hóa chuỗi và lọc danh sách việc

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: chưa dùng task trước; tái sử dụng `parseId`, `parseFlag` (`src/utils/input.js`) và `isValidDate` (`src/utils/date.js`).
- Produces:
  - `normalizeText(text) -> string`: tách dấu bằng NFD, xóa dấu tổ hợp, đổi `đ`/`Đ` thành `d`, đổi về chữ thường, `trim` và gom nhiều khoảng trắng thành một dấu cách.
  - `parseTaskFilters(query) -> { ok: true, filters } | { ok: false, message }`: kiểm tra tên tham số chỉ thuộc `q`, `done`, `assignee_id`, `due_from`, `due_to`; kiểm tra kiểu giá trị và điều kiện `due_from <= due_to`; bỏ qua `q`, `assignee_id`, `due_from`, `due_to` khi rỗng (giữ nguyên lỗi `done` khi rỗng hoặc khác `true`/`false`).
  - `filterTasks(tasks, filters) -> Array`: lọc mảng việc theo phép AND, không làm đổi thứ tự gốc; loại việc có `due_date: null` khi có `due_from` hoặc `due_to`.

- [ ] **Step 1: Tạo `src/utils/task-filter.js` và cài đặt 3 hàm `normalizeText`, `parseTaskFilters`, `filterTasks` theo mô tả trên.**
- [ ] **Step 2: Kiểm tra trực tiếp hàm chuẩn hóa và lọc trên `data/tasks.json`**

Run: `node -e "const { normalizeText, parseTaskFilters, filterTasks } = require('./src/utils/task-filter'); const tasks = require('./data/tasks.json'); console.log(normalizeText('  Đăng   Nhập ')); const r1 = parseTaskFilters(new URLSearchParams('q=dang nhap&done=false&assignee_id=3')); console.log(filterTasks(tasks, r1.filters).map(t => t.id).join(',')); const r2 = parseTaskFilters(new URLSearchParams('due_from=2026-12-10&due_to=2026-12-14')); console.log(filterTasks(tasks, r2.filters).map(t => t.id).join(',')); const r3 = parseTaskFilters(new URLSearchParams('search=demo')); console.log(r3.ok);"`
Expected: in lần lượt `dang nhap`, `5`, `2,3,5`, `false`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, test cũ qua hết (`pass 6`, `fail 0`).

- [ ] **Step 3: Dừng để đọc diff (không commit).**

### Task 2: Nối bộ lọc vào `handleListTasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskFilters`, `filterTasks` (Task 1).
- Produces: `GET /tasks` hỗ trợ đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và bảng mô tả cập nhật trong `docs/api.md`.

- [ ] **Step 1: Trong `handleListTasks` (`src/routes/tasks.js`), gọi `parseTaskFilters(query)`. Nếu `!result.ok`, trả `sendError(res, 400, 'INVALID_QUERY', result.message)`. Nếu hợp lệ, trả `sendJson(res, 200, filterTasks(readTasks(), result.filters))`.**
- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md` ghi rõ các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.**
- [ ] **Step 3: Kiểm tra endpoint bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, mảng gồm việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?q=ANDROID"`
Expected: HTTP 200, mảng gồm việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, mảng gồm việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, mảng đủ 6 việc `#1, #2, #3, #4, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"`
Expected: HTTP 200, mảng gồm việc `#3`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?search=demo"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

- [ ] **Step 4: Dừng để đọc diff (không commit).**

### Task 3: Viết test tự động cho tìm kiếm và lọc trong tệp test mới

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks` đã cập nhật (Task 2), `startApp` (`test/test-helpers.js`).
- Produces: bộ test tự động cho các tình huống tìm kiếm, lọc kết hợp, trường hợp biên và lỗi 400, không sửa tệp test cũ.

- [ ] **Step 1: Tạo `test/task-search-filter.test.js` dùng `startApp` với dữ liệu 6 việc giống `data/tasks.json`, viết các test cho tìm không dấu, hoa thường, khoảng trắng thừa, rỗng, không kết quả (`q=Linh`), lọc người phụ trách, lọc theo khoảng hạn (loại việc chưa đặt hạn), kết hợp nhiều bộ lọc và các trường hợp trả 400 `INVALID_QUERY`.**
- [ ] **Step 2: Chạy kiểm tra tên và toàn bộ bộ test**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, tất cả test cũ và test mới đều qua (`fail 0`).

Run: `git status --short data/ test/tasks.test.js`
Expected: không in gì (không làm đổi dữ liệu gốc và test cũ).

- [ ] **Step 3: Dừng để đọc diff (không commit).**

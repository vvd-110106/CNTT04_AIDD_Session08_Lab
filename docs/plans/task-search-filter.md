# Plan: tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

> Mỗi task kết thúc bằng bước kiểm tra có lệnh và kết quả cụ thể, rồi dừng để người giao việc đọc diff (không tự commit theo `AGENTS.md`). Không sửa `data/`, test có sẵn, không cài gói npm.

### Task 1: Chuẩn hóa chuỗi tìm kiếm và kiểm tra tham số truy vấn

**Files:**
- Create: `src/utils/task-query.js`

**Interfaces:**
- Consumes: không phụ thuộc task trước; dùng lại `parseId`, `parseFlag` (`src/utils/input.js`) và `isValidDate` (`src/utils/date.js`).
- Produces:
  - `ALLOWED_QUERY_PARAMS`: tập 5 tên tham số hợp lệ (`q`, `done`, `assignee_id`, `due_from`, `due_to`).
  - `normalizeSearchText(text) -> string`: chuyển chuỗi sang dạng NFD, bỏ dấu tổ hợp tiếng Việt, thay `đ`/`Đ` thành `d`, đổi thường, bỏ khoảng trắng đầu/cuối và gom khoảng trắng liên tiếp ở giữa về 1 dấu cách.
  - `parseTaskQuery(query) -> { ok: true, filters } | { ok: false, message }`:
    - Từ chối bất kỳ tên tham số nào không nằm trong `ALLOWED_QUERY_PARAMS`.
    - `q`: nếu không có hoặc `normalizeSearchText(q) === ''` thì `filters.q = null`; ngược lại lưu chuỗi đã chuẩn hóa.
    - `done`: giữ nguyên hành vi cũ — nếu có `done`, gọi `parseFlag(query.get('done'))`, trả `{ ok: false, message }` khi `undefined` (kể cả `done=` rỗng hoặc `done=maybe`).
    - `assignee_id`: nếu không có hoặc rỗng (`''`) thì `null`; ngược lại dùng `parseId(...)`, trả `{ ok: false, message }` khi `null`.
    - `due_from`, `due_to`: nếu không có hoặc rỗng (`''`) thì `null`; ngược lại kiểm bằng `isValidDate(...)`, trả `{ ok: false, message }` khi không hợp lệ; nếu cả hai đều có mà `due_from > due_to` thì trả `{ ok: false, message }`.

- [ ] **Step 1: Tạo `src/utils/task-query.js` với `normalizeSearchText` và `parseTaskQuery` đúng chữ ký và quy tắc trên.**
- [ ] **Step 2: Kiểm tra trực tiếp bằng lệnh Node trên các trường hợp hợp lệ, rỗng và đầu vào sai**

Run: `node -e "const { normalizeSearchText, parseTaskQuery } = require('./src/utils/task-query'); console.log(normalizeSearchText('  Đăng   Nhập  ')); console.log(normalizeSearchText('Đặt phòng')); console.log(parseTaskQuery(new URLSearchParams('q=   &assignee_id=&due_from=&due_to=')).filters); console.log(parseTaskQuery(new URLSearchParams('assignee_id=abc')).ok); console.log(parseTaskQuery(new URLSearchParams('due_from=2026-02-30')).ok); console.log(parseTaskQuery(new URLSearchParams('due_from=2026-12-20&due_to=2026-12-10')).ok); console.log(parseTaskQuery(new URLSearchParams('search=demo')).ok);"`
Expected: in lần lượt `dang nhap`, `dat phong`, `{ q: null, done: null, assigneeId: null, dueFrom: null, dueTo: null }`, `false`, `false`, `false`, `false`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để đọc diff (không commit).**

---

### Task 2: Viết hàm lọc mảng việc theo đối tượng `filters`

**Files:**
- Modify: `src/utils/task-query.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `parseTaskQuery` (Task 1).
- Produces:
  - `filterTasks(tasks, filters) -> Array`: lọc danh sách việc theo phép AND trên mọi điều kiện khác `null` trong `filters`, giữ nguyên thứ tự gốc của `tasks`:
    - `filters.q`: `normalizeSearchText(task.title).includes(filters.q)`.
    - `filters.done`: `task.done === filters.done`.
    - `filters.assigneeId`: `task.assignee_id === filters.assigneeId`.
    - `filters.dueFrom`: `task.due_date !== null && task.due_date >= filters.dueFrom`.
    - `filters.dueTo`: `task.due_date !== null && task.due_date <= filters.dueTo`.

- [ ] **Step 1: Bổ sung `filterTasks(tasks, filters)` và xuất thêm hàm này trong `module.exports` của `src/utils/task-query.js`.**
- [ ] **Step 2: Kiểm tra `filterTasks` trên dữ liệu `data/tasks.json`**

Run: `node -e "const { parseTaskQuery, filterTasks } = require('./src/utils/task-query'); const tasks = require('./data/tasks.json'); const run = qs => filterTasks(tasks, parseTaskQuery(new URLSearchParams(qs)).filters).map(t => t.id).join(','); console.log(run('q=dang nhap')); console.log(run('q=dat phong')); console.log(run('q=Linh')); console.log(run('due_from=2026-12-10&due_to=2026-12-14')); console.log(run('q=dang nhap&done=false&assignee_id=3'));"`
Expected: in lần lượt `1,5`, `4`, chuỗi rỗng `""`, `2,3,5`, `5`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để đọc diff (không commit).**

---

### Task 3: Tích hợp vào `handleListTasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskQuery` (Task 1), `filterTasks` (Task 2).
- Produces: endpoint `GET /tasks` hỗ trợ đầy đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` trả đúng mã HTTP và `INVALID_QUERY`; dòng `GET /tasks` trong `docs/api.md` cập nhật đủ hợp đồng cho app của Hà.

- [ ] **Step 1: Trong `handleListTasks` (`src/routes/tasks.js`), thay đoạn chỉ đọc `done` bằng lời gọi `parseTaskQuery(query)`; nếu `!parsed.ok` thì gọi `sendError(res, 400, 'INVALID_QUERY', parsed.message)`, ngược lại gọi `sendJson(res, 200, filterTasks(readTasks(), parsed.filters))`. Giữ nguyên danh sách export của `src/routes/tasks.js` chỉ gồm các hàm `handle...`.**
- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong bảng của `docs/api.md` mô tả đủ các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.**
- [ ] **Step 3: Gọi thử các tiêu chí của spec bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?q=báo cáo"`
Expected: HTTP 200, việc `#3`.

Run: `node scripts/try-request.js GET "/tasks?q=ANDROID"`
Expected: HTTP 200, việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, việc `#4`.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?q=   "`
Expected: HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?q=Linh"`
Expected: HTTP 200, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, việc `#2, #3`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: HTTP 200, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2, #3, #5`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, việc `#3, #6`.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, việc `#1, #2`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"`
Expected: HTTP 200, việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"`
Expected: HTTP 200, việc `#3`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=&due_from=&due_to="`
Expected: HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?search=demo"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

- [ ] **Step 4: Dừng để đọc diff (không commit).**

---

### Task 4: Thêm bộ test tự động cho tìm kiếm và lọc `GET /tasks`

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks` đã cập nhật (Task 3), `startApp` (`test/test-helpers.js`).
- Produces: tệp test `test/task-search-filter.test.js` kiểm tra tự động toàn bộ các tiêu chí của `docs/specs/task-search-filter.md` mà không chỉnh sửa `test/tasks.test.js` hay `data/`.

- [ ] **Step 1: Tạo `test/task-search-filter.test.js` dùng `node:test` và `startApp` với 6 việc mẫu khớp `data/tasks.json`; viết các nhóm test: tìm kiếm theo `q` (có dấu, hoa thường, không dấu gồm `đ`/`Đ`, khoảng trắng thừa, rỗng, chỉ khoảng trắng, không tìm tên người phụ trách), lọc theo `assignee_id` và `due_from`/`due_to` (gộp hai đầu, một đầu, loại `due_date: null`), kết hợp nhiều bộ lọc AND, và các trường hợp trả 400 `INVALID_QUERY` (sai kiểu, ngày không có thật, `due_from > due_to`, tham số lạ, `done=maybe`).**
- [ ] **Step 2: Chạy kiểm tra quy ước tên, toàn bộ test và xác nhận không đổi dữ liệu gốc**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test cũ (6 test) và test mới đều qua (`fail 0`).

Run: `git status --short data/ test/tasks.test.js`
Expected: không in gì.

- [ ] **Step 3: Dừng để đọc diff (không commit).**

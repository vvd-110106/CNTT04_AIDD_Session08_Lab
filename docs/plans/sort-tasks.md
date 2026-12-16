# Sắp xếp danh sách việc Implementation Plan

> Plan đã rà soát và sửa lại từ spec `docs/specs/sort-tasks.md`. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), kết hợp được với `done`, xếp đúng tiếng Việt, giữ việc `due_date: null` ở cuối và trả 400 `INVALID_QUERY` khi `sort` sai hoặc rỗng.

**Architecture:** Tách logic kiểm tra và sắp xếp vào `src/utils/sort.js` (`parseSort`, `compareByDue`, `compareByTitle`, `sortTasks`); `handleListTasks` trong `src/routes/tasks.js` gọi `parseSort` và `sortTasks` sau bước lọc `done`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Viết hàm so sánh theo hạn (có xử lý `due_date: null`) và theo tên tiếng Việt

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: không phụ thuộc task trước.
- Produces:
  - `compareByDue(a, b, desc = false) -> number`: việc có `due_date: null` luôn xếp sau việc có hạn (cả khi `desc = false` và `desc = true`); hai việc cùng `null` hoặc trùng hạn thì xếp theo `a.id - b.id`; hai việc có hạn khác nhau so theo chuỗi `YYYY-MM-DD`, đảo dấu khi `desc = true`.
  - `compareByTitle(a, b, desc = false) -> number`: so `title` bằng `localeCompare(..., 'vi')` (để `Đ` đứng sau `D`, trước `G`), đảo chiều khi `desc = true`, trùng tên thì xếp theo `a.id - b.id`.

- [ ] **Step 1: Tạo `src/utils/sort.js` và cài đặt `compareByDue(a, b, desc)` và `compareByTitle(a, b, desc)` theo chữ ký trên.**
- [ ] **Step 2: Kiểm tra trực tiếp trên đủ 6 việc của `data/tasks.json` (không lọc bỏ việc `#4`)**

Run: `node -e "const { compareByDue, compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort((a,b) => compareByDue(a,b,false)).map(x => x.id).join(',')); console.log([...t].sort((a,b) => compareByDue(a,b,true)).map(x => x.id).join(',')); console.log([...t].sort((a,b) => compareByTitle(a,b,false)).map(x => x.id).join(',')); console.log([...t].sort((a,b) => compareByTitle(a,b,true)).map(x => x.id).join(','));"`
Expected: in lần lượt `1,2,5,3,6,4`, `6,3,5,2,1,4`, `2,1,4,3,5,6`, `6,5,3,4,1,2`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để Nam đọc diff (không commit).**

---

### Task 2: Viết hàm kiểm tra giá trị `sort` và hàm sắp xếp danh sách `sortTasks`

**Files:**
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: `compareByDue`, `compareByTitle` (Task 1).
- Produces:
  - `ALLOWED_SORTS`: tập 4 giá trị hợp lệ `['due_date', '-due_date', 'title', '-title']`.
  - `parseSort(raw) -> string | null`: nhận chuỗi từ `query.get('sort')`, trả lại chính chuỗi đó nếu thuộc `ALLOWED_SORTS`, ngược lại (gồm cả chuỗi rỗng `''`) trả `null`.
  - `sortTasks(tasks, sortKey) -> Array`: trả bản sao mảng `tasks` (không đột biến mảng đầu vào) đã xếp theo `sortKey` bằng `compareByDue` hoặc `compareByTitle`.

- [ ] **Step 1: Bổ sung `parseSort(raw)` và `sortTasks(tasks, sortKey)` vào `src/utils/sort.js` và xuất thêm hai hàm này.**
- [ ] **Step 2: Kiểm tra `parseSort` và `sortTasks` với các giá trị hợp lệ, sai và rỗng**

Run: `node -e "const { parseSort, sortTasks } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(parseSort('due_date'), parseSort('-title'), parseSort('priority'), parseSort('')); console.log(sortTasks(t.filter(x => !x.done), 'due_date').map(x => x.id).join(',')); console.log(sortTasks(t.filter(x => !x.done), 'title').map(x => x.id).join(','));"`
Expected: in lần lượt `due_date -title null null`, `2,5,3,6,4`, `2,4,3,5,6`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để Nam đọc diff (không commit).**

---

### Task 3: Nối tham số `sort` vào `handleListTasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseSort`, `sortTasks` (Task 2).
- Produces: endpoint `GET /tasks` hỗ trợ `sort=due_date|-due_date|title|-title` kết hợp được với `done=true|false`, trả 400 `INVALID_QUERY` khi `sort` sai hoặc rỗng; dòng `GET /tasks` trong `docs/api.md` cập nhật đầy đủ.

- [ ] **Step 1: Trong `handleListTasks` (`src/routes/tasks.js`), nếu `query.has('sort')`, gọi `parseSort(query.get('sort'))`; nếu kết quả `null` thì trả `sendError(res, 400, 'INVALID_QUERY', 'Tham số sort chỉ nhận due_date, -due_date, title hoặc -title.')`; nếu hợp lệ thì gọi `tasks = sortTasks(tasks, sortKey)` sau bước lọc `done`.**
- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md` nêu rõ tham số `?sort=due_date|-due_date|title|-title` (dùng riêng hoặc kết hợp `?done=...`) và lỗi 400 `INVALID_QUERY`.**
- [ ] **Step 3: Kiểm tra từng tiêu chí của spec bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, mảng 6 việc theo thứ tự `#1, #2, #5, #3, #6, #4`.

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, mảng 6 việc theo thứ tự `#6, #3, #5, #2, #1, #4`.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, mảng 6 việc theo thứ tự `#2, #1, #4, #3, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, mảng 6 việc theo thứ tự `#6, #5, #3, #4, #1, #2`.

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, mảng 5 việc theo thứ tự `#2, #5, #3, #6, #4`.

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=title"`
Expected: HTTP 200, mảng 5 việc theo thứ tự `#2, #4, #3, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, mảng 6 việc giữ nguyên thứ tự gốc `#1, #2, #3, #4, #5, #6`.

- [ ] **Step 4: Dừng để Nam đọc diff (không commit).**

---

### Task 4: Thêm bộ test tự động cho sắp xếp `GET /tasks`

**Files:**
- Create: `test/sort-tasks.test.js`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 3), `startApp` (`test/test-helpers.js`).
- Produces: tệp test mới `test/sort-tasks.test.js` kiểm tra tự động mọi kiểu sắp xếp, trường hợp `due_date: null`, tiếng Việt có `Đ`, trùng giá trị, kết hợp `done=false` và lỗi 400 `INVALID_QUERY`, không sửa `test/tasks.test.js`.

- [ ] **Step 1: Tạo `test/sort-tasks.test.js` dùng `node:test` và `startApp` kiểm tra `sort=due_date`, `sort=-due_date` (kể cả việc `due_date: null` và hai việc cùng hạn), `sort=title`, `sort=-title` (có chữ `Đ`), kết hợp `done=false&sort=due_date`, `sort=priority` và `sort=` trả 400 `INVALID_QUERY`, và `GET /tasks` không có `sort` giữ nguyên thứ tự.**
- [ ] **Step 2: Chạy kiểm tra quy ước tên, toàn bộ test và xác nhận không sửa dữ liệu hay test cũ**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test cũ (6 test) và test mới đều qua (`fail 0`).

Run: `git status --short data/ test/tasks.test.js`
Expected: không in gì.

- [ ] **Step 3: Dừng để Nam đọc diff (không commit).**

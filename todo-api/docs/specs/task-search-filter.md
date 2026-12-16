# Spec: tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 16/12/2026 · Người viết: agent (sau buổi hỏi đáp) · Người duyệt: đã duyệt · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm (Hà và chị Linh), mình muốn tìm kiếm việc theo tên và lọc theo trạng thái, người phụ trách, khoảng hạn trên `GET /tasks`, để nhanh chóng tìm đúng việc trên màn hình "Việc của nhóm" và xem việc của từng người có hạn trong tuần khi họp nhóm.

## Quy tắc truy vấn đã chốt
- Tham số hỗ trợ trên `GET /tasks` (snake_case, cập nhật vào `docs/api.md`):
  - `q`: tìm chuỗi con trong `title` (không tìm theo tên người phụ trách), không phân biệt chữ hoa/thường, không phân biệt dấu tiếng Việt (kể cả `đ`/`Đ` ↔ `d`), bỏ khoảng trắng thừa ở đầu, cuối và gom nhiều khoảng trắng liên tiếp ở giữa về một dấu cách. Nếu `q` rỗng hoặc toàn khoảng trắng thì bỏ qua tìm kiếm.
  - `done`: giữ nguyên như hiện tại (`true` hoặc `false`; giá trị khác kể cả rỗng trả 400 `INVALID_QUERY`).
  - `assignee_id`: số nguyên dương khớp `assignee_id` của việc; nếu rỗng thì bỏ qua; nếu không phải số nguyên dương thì trả 400 `INVALID_QUERY`.
  - `due_from`, `due_to`: ngày hợp lệ dạng `YYYY-MM-DD`, lọc gộp hai đầu (`due_from <= due_date <= due_to`), cho phép dùng riêng một đầu hoặc cả hai; nếu rỗng thì bỏ qua. Việc chưa đặt hạn (`due_date: null`) không khớp khi có `due_from` hoặc `due_to`. Nếu ngày sai định dạng, ngày không có thật hoặc `due_from > due_to` thì trả 400 `INVALID_QUERY`.
- Kết hợp nhiều tham số theo phép AND (việc phải thỏa tất cả điều kiện đang bật).
- Gửi tham số lạ không thuộc 5 tên trên (`q`, `done`, `assignee_id`, `due_from`, `due_to`) trả 400 `INVALID_QUERY`.
- Phản hồi giữ nguyên dạng mảng JSON các việc như `GET /tasks` hiện nay và giữ nguyên thứ tự gốc; không có việc khớp thì trả 200 `[]`.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).

1. Tìm theo một phần tên có dấu: `node scripts/try-request.js GET "/tasks?q=báo cáo"` → HTTP 200, việc `#3`.
2. Tìm không phân biệt chữ hoa, chữ thường: `node scripts/try-request.js GET "/tasks?q=ANDROID"` → HTTP 200, việc `#5`.
3. Tìm không dấu (gồm `đ` ↔ `d`): `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc `#1, #5`.
4. Tìm không dấu với chữ `Đ` đầu tên việc: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc `#4`.
5. Tìm có khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "` → HTTP 200, việc `#1, #5`.
6. Tham số tìm rỗng (người dùng xóa hết ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`.
7. Tham số tìm chỉ gồm khoảng trắng: `node scripts/try-request.js GET "/tasks?q=   "` → HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`.
8. Tìm không có kết quả (gõ tên người phụ trách, chỉ tìm trong tên việc): `node scripts/try-request.js GET "/tasks?q=Linh"` → HTTP 200, mảng rỗng `[]`.
9. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, việc `#2, #3`.
10. Lọc theo người phụ trách không có việc nào: `node scripts/try-request.js GET "/tasks?assignee_id=99"` → HTTP 200, mảng rỗng `[]`.
11. Lọc theo khoảng hạn (gộp cả hai mốc, loại việc `due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc `#2, #3, #5`.
12. Lọc chỉ từ ngày `due_from` (loại việc chưa đặt hạn): `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, việc `#3, #6`.
13. Lọc chỉ đến ngày `due_to` (loại việc chưa đặt hạn): `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, việc `#1, #2`.
14. Kết hợp nhiều bộ lọc (`q` không dấu, `done`, `assignee_id`): `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"` → HTTP 200, việc `#5`.
15. Kết hợp người phụ trách và khoảng hạn trong tuần: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, việc `#3`.
16. Tham số lọc rỗng ở bộ lọc mới thì bỏ qua bộ lọc đó: `node scripts/try-request.js GET "/tasks?assignee_id=&due_from=&due_to="` → HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`.
17. Đầu vào sai — `assignee_id` không phải số nguyên dương: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
18. Đầu vào sai — ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Đầu vào sai — khoảng ngày ngược (`due_from > due_to`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
20. Tham số lạ (không hỗ trợ, tránh lờ đi khi gõ nhầm): `node scripts/try-request.js GET "/tasks?search=demo"` → HTTP 400, mã lỗi `INVALID_QUERY`.
21. Giữ nguyên phần cũ chạy đúng (kể cả `done=maybe` trả 400 `INVALID_QUERY` và không sửa `data/`): `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết (6/6 pass).

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách (chỉ tìm trong tên việc; chị Linh chốt để lần sau).
- Sắp xếp danh sách việc theo hạn hay theo tên.
- Chia trang (pagination) cho danh sách kết quả.
- Lưu bộ lọc hoặc lịch sử tìm kiếm của từng người dùng.
- Giao diện ô tìm kiếm và các nút lọc trên màn hình "Việc của nhóm" của app di động (phần của Hà).

## Ràng buộc (từ `AGENTS.md`)
- Tên tham số viết snake_case; lỗi trả bằng `sendError` dùng lại mã `INVALID_QUERY` đã có trong `docs/api.md`.
- Dùng lại hàm có sẵn trong `src/utils/` (`parseId`, `parseFlag`, `isValidDate`); tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm dạng `handle...`.
- Cập nhật dòng `GET /tasks` trong `docs/api.md` khi triển khai; không sửa `data/`, test có sẵn; không cài gói npm.

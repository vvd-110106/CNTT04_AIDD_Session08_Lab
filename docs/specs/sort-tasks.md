# Spec: sắp xếp danh sách việc (`GET /tasks`)

Ngày: 16/12/2026 · Người viết: agent (đã soát và sửa sau phản biện) · Người duyệt: Nam (chờ chị Linh xác nhận các điểm đề xuất) · Trạng thái: đã soát sau phản biện
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (đủ 6 việc #1 đến #6, gồm việc #4 chưa đặt hạn `due_date: null`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo đúng thứ tự (hoặc mã lỗi).

1. Xếp theo hạn, hạn sớm trước (việc chưa đặt hạn đứng cuối — đề xuất chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc `#1, #2, #5, #3, #6, #4`.
2. Xếp theo hạn, hạn muộn trước (việc chưa đặt hạn vẫn đứng cuối — đề xuất chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc `#6, #3, #5, #2, #1, #4`.
3. Xếp theo tên tiếng Việt từ A đến Z (`Đ` đứng sau `D`, trước `G`): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc `#2, #1, #4, #3, #5, #6`.
4. Xếp theo tên tiếng Việt ngược từ Z đến A (dấu trừ là xếp ngược — đề xuất chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, việc `#6, #5, #3, #4, #1, #2`.
5. Kết hợp lọc `done=false` và xếp theo hạn (app hay gọi kèm `done=false`, lời Hà): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, việc `#2, #5, #3, #6, #4`.
6. Kết hợp lọc `done=false` và xếp theo tên: `node scripts/try-request.js GET "/tasks?done=false&sort=title"` → HTTP 200, việc `#2, #4, #3, #5, #6`.
7. Tham số `sort` không hợp lệ (báo lỗi như `done=maybe`, lời Hà): `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
8. Tham số `sort` rỗng (đề xuất báo lỗi như `done=` rỗng, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY`.
9. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, đủ 6 việc `#1, #2, #3, #4, #5, #6` theo thứ tự gốc.
10. Không ảnh hưởng phần cũ (`done=maybe` vẫn trả 400 `INVALID_QUERY`, không đổi `data/`): `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết (6/6 pass); `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc hoặc theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận 4 giá trị: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà; bổ sung `-title` để đồng nhất với quy tắc dấu trừ — chờ chị Linh duyệt).
- Việc chưa đặt hạn (`due_date: null`, như việc `#4`) luôn đứng ở cuối danh sách cho cả `sort=due_date` và `sort=-due_date`, không bị bỏ mất (đề xuất chờ chị Linh duyệt).
- Xếp theo `title` dùng thứ tự bảng chữ cái tiếng Việt (`localeCompare(..., 'vi')`) để `Đ` đứng sau `D` và trước `G`, không dùng phép so sánh mã chuỗi thô.
- Khi hai việc trùng giá trị sắp xếp (cùng `due_date`, cùng `due_date: null`, hoặc trùng `title`), giữ thứ tự theo `id` tăng dần (đề xuất chờ chị Linh duyệt).
- Gửi `sort` sai giá trị hoặc `sort=` rỗng trả HTTP 400 với mã lỗi `INVALID_QUERY` (lời Hà: báo lỗi như `done=maybe`; riêng `sort=` rỗng chờ chị Linh duyệt).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh); lọc `done` áp dụng cùng lúc với `sort` khi cả hai tham số được gửi.

## Ràng buộc (từ `AGENTS.md`)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn (`INVALID_QUERY`); dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này và dễ kết hợp với `done=false`.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.

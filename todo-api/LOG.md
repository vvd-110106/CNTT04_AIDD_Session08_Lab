# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Vũ Văn Đoàn
- Lớp: CNTT4
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `docs/api.md`, `src/routes/tasks.js`, `src/utils/input.js`, `data/tasks.json`. Hỏi: "Hà và chị Linh cần tìm kiếm và lọc danh sách việc để phục vụ màn hình hay tình huống nào trên app?" | Câu mở | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. | Lời Hà |
| 2 | Hỏi: "Ô tìm kiếm sẽ tìm theo trường nào (chỉ tên việc hay cả người phụ trách), và xử lý chữ hoa thường, gõ không dấu, khoảng trắng thừa, ô tìm rỗng thế nào? Đề xuất: tìm chuỗi con trong `title`, không phân biệt hoa thường và dấu, bỏ khoảng trắng thừa, rỗng thì trả đủ danh sách." | Lựa chọn | Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. | Lời chị Linh |
| 3 | Hỏi: "Ngoài `done`, cần thêm những bộ lọc nào? Khi chọn nhiều bộ lọc cùng lúc thì giao (AND) hay hợp (OR), và việc chưa có hạn (`due_date: null`) tính sao khi lọc theo khoảng ngày?" | Lựa chọn | Hà: Nút lọc gồm theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (API đã có rồi), và theo hạn "từ ngày ... đến ngày ...". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời Hà |
| 4 | Hỏi: "Nếu không có việc nào khớp, hoặc app gửi sai giá trị hay nhầm tên tham số thì API trả gì? Có cần sắp xếp hay chia trang không?" | Lựa chọn | Hà: Không tìm thấy gì thì trả mảng rỗng. App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`), gửi tham số mà server không hiểu thì báo lỗi giúp mình. Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay. Chị Linh: Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay. | Lời Hà |
| 5 | Đưa 2 cách: (1) Mở rộng `GET /tasks` với các tham số `q`, `assignee_id`, `due_from`, `due_to` (giữ `done`), tách hàm chuẩn hóa chữ và lọc sang `src/utils/`; (2) Thêm route mới `/tasks/search`. Khuyên Cách 1. Hỏi: "Mình chọn cách nào?" | Cách làm | Cách 1. App đang gọi `GET /tasks`, tên tham số theo snake_case đúng quy ước `AGENTS.md`. | Đồng ý đề xuất |
| 6 | Trình bày lại phần thiết kế: 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`; lọc ngày gộp hai đầu (`due_from <= due_date <= due_to`); tham số lạ, giá trị sai hoặc `due_from > due_to` trả 400 `INVALID_QUERY`; `q`, `assignee_id`, `due_from`, `due_to` rỗng thì bỏ qua bộ lọc đó. Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Bổ sung rõ giữ nguyên cách kiểm `done` hiện có (`done=` rỗng vẫn trả 400 `INVALID_QUERY` để không đổi hành vi cũ), còn lại đúng rồi. | Mình quyết (giữ hành vi lọc `done` cũ) |
| 7 | Báo đã tạo spec ở `docs/specs/task-search-filter.md` và hỏi xác nhận duyệt. | Khác | (Chưa trả lời vội, dừng lại để kiểm spec theo chuẩn trước) | Mình quyết (tự kiểm spec rồi mới duyệt) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Mở rộng trực tiếp `GET /tasks` với 4 tham số mới `q`, `assignee_id`, `due_from`, `due_to` cùng tham số cũ `done`, giữ nguyên định dạng JSON mảng việc và thứ tự gốc (lời Hà, lời chị Linh, đề xuất của agent mình đồng ý).
- Tham số `q` chỉ tìm chuỗi con trong `title`, không tìm theo tên người phụ trách; không phân biệt hoa/thường, không phân biệt dấu tiếng Việt kể cả `đ`/`d`, bỏ khoảng trắng thừa ở đầu, cuối và giữa các từ (lời chị Linh, lời Hà).
- Khi `q` rỗng hoặc chỉ gồm khoảng trắng thì bỏ qua tìm kiếm và trả toàn bộ danh sách; tương tự với `assignee_id`, `due_from`, `due_to` rỗng thì bỏ qua bộ lọc tương ứng (lời Hà, mình quyết).
- Lọc theo người phụ trách dùng `assignee_id` là số nguyên dương; nếu hợp lệ nhưng không có việc nào thì trả 200 `[]`, nếu không phải số nguyên dương thì trả 400 `INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Lọc theo khoảng hạn dùng `due_from` và `due_to` dạng `YYYY-MM-DD`, so sánh gộp cả hai mốc đầu cuối (`due_from <= due_date <= due_to`), cho phép truyền một trong hai; việc có `due_date: null` bị loại khi có lọc hạn (lời chị Linh, đề xuất của agent mình đồng ý).
- Khi truyền nhiều tham số cùng lúc thì kết hợp bằng phép AND (phải thỏa hết các điều kiện đang bật) (lời Hà).
- Mọi đầu vào truy vấn sai (`done` khác `true`/`false`, `assignee_id` sai kiểu, ngày không hợp lệ, `due_from > due_to`) hoặc tên tham số lạ không nằm trong danh sách 5 tham số hỗ trợ đều trả 400 với mã lỗi `INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Chưa làm sắp xếp, chia trang và tìm kiếm theo tên người phụ trách trong lần này (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 6/7 mục đạt (chưa có tiêu chí rõ trường hợp khoảng trắng thừa ở giữa từ và thiếu tiêu chí kiểm `q` chỉ tìm trong tên việc chứ không tìm theo tên người phụ trách).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự sửa tay trực tiếp trong `docs/specs/task-search-filter.md`: bổ sung tiêu chí 4 (`q=dat phong` với chữ `Đ`), tiêu chí 5 (`q=  đăng   nhập  `), tiêu chí 7 (`q=   `), tiêu chí 8 (`q=Linh` trả `[]` để khóa yêu cầu không tìm tên người phụ trách) và đối chiếu lại từng số việc `#1`–`#6` với `data/tasks.json`.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt (21 tiêu chí, đủ 7/7 loại trường hợp biên).

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (4 task, 20/20 tiêu chí của spec có lệnh kiểm trong plan).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Plan chia hợp lý thành 4 task theo đúng thứ tự phụ thuộc (Task 1 chuẩn hóa chữ và parse tham số, Task 2 hàm lọc, Task 3 nối vào `handleListTasks` và cập nhật `docs/api.md`, Task 4 viết test mới), không có task nào ôm cả tính năng hay viết sẵn thân hàm. Lần đọc đầu thấy Task 3 thiếu lệnh kiểm cho trường hợp `q=   ` và `assignee_id=&due_from=&due_to=`, mình đã tự bổ sung trực tiếp hai dòng `Run:`/`Expected:` vào Task 3 và kiểm lại `check.mjs plan` đạt 7/7.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 8 | 0 | Không |
| Plan | 1 | 0 | Không |

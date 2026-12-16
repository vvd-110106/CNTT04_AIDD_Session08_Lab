# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 16/20 | 20/20 |
| Số dòng của plan | 86 | 161 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Độ chi tiết khi tách việc (Số task: 3 vs 4) | Plan tự viết: Task 1; Plan của agent: Task 1 và Task 2 | Plan tự viết gộp cả chuẩn hóa chuỗi, parse/validate tham số và lọc mảng việc vào chung một Task 1. Plan của agent tách riêng Task 1 (chuẩn hóa chữ và kiểm tra đầu vào `parseTaskQuery`) với Task 2 (lọc mảng `filterTasks`), giúp kiểm lỗi đầu vào độc lập trước khi viết logic lọc và đọc diff từng bước gọn hơn. |
| Độ phủ lệnh kiểm theo spec (Tiêu chí có lệnh kiểm: 16/20 vs 20/20) | Plan tự viết: Task 2; Plan của agent: Task 3 | Plan tự viết chỉ liệt kê 8 lệnh `try-request.js` đại diện ở Task 2 và bỏ sót lệnh kiểm cụ thể cho các trường hợp biên như `q=báo cáo`, `q=dat phong`, `assignee_id=99`, `due_from=2026-02-30`. Plan của agent liệt kê đủ 20 lệnh ở Task 3 khớp từng tiêu chí của spec nên dễ rà sót hơn khi nghiệm thu. |
| Độ gọn của tài liệu (Số dòng: 86 vs 161) | Plan tự viết: Task 1–3; Plan của agent: Task 1–4 | Plan tự viết ngắn gần một nửa (86 dòng so với 161 dòng), đọc lướt nhanh để nắm luồng triển khai. Plan của agent dài hơn chủ yếu vì lặp lại nhiều cặp `Run:`/`Expected:` rời nhau ở Task 3; nếu gom nhóm vài lệnh ngắn cùng loại thì đỡ dài mà vẫn giữ nguyên độ phủ. |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Cả hai plan đều đạt 0 task kiểm mơ hồ và 0 lỗi thứ tự phụ thuộc, cho thấy khung `Files` – `Interfaces` – `Run`/`Expected` giữ cấu trúc bám đúng chuẩn ngay cả khi viết tay.
- Plan của agent nhỉnh hơn về mức chia nhỏ (4 task so với 3 task) và độ phủ tiêu chí (20/20 so với 16/20) vì tách riêng bước parse/validate khỏi bước lọc và đối chiếu đủ từng tiêu chí truy vấn.
- Plan tự viết gọn hơn rõ rệt (86 dòng so với 161 dòng) nên dễ đọc nhanh tổng thể, nhưng lại để lọt 4 tiêu chí biên chưa có lệnh kiểm tường minh.
- Lần sau tự viết plan, mình sẽ tách riêng phần kiểm tra đầu vào thành một task độc lập thay vì gộp chung trong Task 1, đồng thời đối chiếu đủ 20/20 tiêu chí của spec để không bỏ sót lệnh kiểm nào.

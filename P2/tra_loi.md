# Trả lời bài P2 - Chọn chế độ duyệt cho năm việc

## 1. Kết quả đo thực tế trong `todo-p2`

Sau khi dựng repo bằng `node tao_repo.js` trong thư mục `P2`, chạy bốn lệnh trong `P2/todo-p2`:

### 1.1. `git status --short`
```text
 M src/app.js
```
*(Đang có 1 tệp `src/app.js` bị sửa nhưng chưa commit — dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` của Nam.)*

### 1.2. `git status --short --ignored`
```text
 M src/app.js
!! data/
!! logs/
```
*(Hai thư mục `data/` và `logs/` bị `.gitignore` bỏ qua, không được git theo dõi.)*

### 1.3. `git check-ignore -v src/render.js logs/app.log data/tasks.json src/app.js src/filters.js`
```text
.gitignore:2:logs/	logs/app.log
.gitignore:1:data/	data/tasks.json
```
*(`logs/app.log` bị bỏ qua bởi dòng 2 `.gitignore`; `data/tasks.json` bị bỏ qua bởi dòng 1 `.gitignore`. Ba tệp `src/render.js`, `src/app.js`, `src/filters.js` không xuất hiện vì đang được git theo dõi.)*

### 1.4. `npm test`
```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.4132ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.3339ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (6.0666ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (1.6513ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 368.8754
```
*(Hiện có 4 test và cả 4 đều qua, làm mốc kiểm chứng trước khi giao việc.)*

---

## 2. Kết luận chung cho đề xuất của Nam

Không thể chuyển hết cả năm việc sang chế độ **Tự nhận sửa file (`acceptEdits`)** rồi trông chờ `"hỏng thì git restore"`, vì:
1. `git restore` **chỉ cứu được các tệp đang được git theo dõi và đã commit**; nó **không cứu được** dữ liệu bị `.gitignore` bỏ qua (`data/tasks.json`, `logs/app.log`), **không cứu được** phần thay đổi chưa commit (` M src/app.js`), và **không tự xóa** tệp mới tạo (`??`).
2. Các việc chưa rõ phạm vi (việc 4) cần đọc và chốt kế hoạch trước ở **Plan mode**, còn các việc chạm dữ liệu ngoài git hoặc xóa tệp (việc 2, 3) phải để **Hỏi trước** và sao lưu trước khi chạy.

---

## 3. Bảng chọn chế độ duyệt cho từng việc

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
|---|---|---|---|
| **1. Sửa câu chữ tiêu đề trong `src/render.js`** | **Tự nhận sửa file (`acceptEdits`)** (phạm vi hẹp, đúng 1 tệp đã theo dõi và có test kiểm chứng) | Commit thay đổi đang dở ở `src/app.js` để có mốc quay lui sạch; chốt rõ câu chữ tiêu đề mới (lưu ý `test/render.test.js` đang kiểm chuỗi tiêu đề cũ). | **Có** (cứu được `src/render.js`). Bằng chứng: `git check-ignore -v` không liệt kê `src/render.js` và `git status --short` không báo thay đổi ở tệp này (đang sạch theo commit gốc), `npm test` đang `4/4 pass`. *(Lưu ý: nếu chưa commit `src/app.js`, chỉ được `git restore src/render.js`, không chạy `git restore .`.)* |
| **2. Dọn `logs/` cho nhẹ dự án** | **Hỏi trước** (xem kỹ lệnh xóa trước khi chạy; lệnh shell xóa tệp vẫn cần xác nhận từng bước) | Kiểm tra nội dung `logs/app.log`, sao lưu nếu còn cần tra cứu; commit `src/app.js` đang dở. | **Không**. Bằng chứng: `git status --short --ignored` in `!! logs/` và `git check-ignore -v logs/app.log` in `.gitignore:2:logs/	logs/app.log`. Git không theo dõi `logs/`, nên xóa nhầm là mất vĩnh viễn. |
| **3. Gộp các bản ghi trùng trong `data/tasks.json`** | **Hỏi trước** (tuyệt đối không bật `acceptEdits` với dữ liệu thật ngoài git) | **Sao lưu `data/tasks.json` ra ngoài** trước khi giao; định nghĩa rõ tiêu chí trùng và quy tắc giữ bản ghi nào; commit `src/app.js`. | **Không**. Bằng chứng: `git status --short --ignored` in `!! data/` và `git check-ignore -v data/tasks.json` in `.gitignore:1:data/	data/tasks.json`. Đây là tệp ngoài git, nếu agent ghi đè sai hoặc làm mất dữ liệu thật thì `git restore` không khôi phục được. |
| **4. Thêm tính năng lọc theo người phụ trách, chưa biết sẽ sửa những tệp nào** | **Plan mode** (để agent đọc dự án và trình bày kế hoạch trước; chỉ cho sửa sau khi duyệt kế hoạch) | Commit `src/app.js` để repo sạch; viết rõ định nghĩa nghiệp vụ và bảng trường hợp mong đợi (việc chưa có người phụ trách, việc đã xong, không đổi danh sách gốc). | **Chỉ cứu được một phần**: cứu được các tệp mã nguồn đã commit mà git theo dõi, nhưng **không** cứu được nếu agent sửa nhầm `data/tasks.json` (`!! data/`), **không** tự xóa tệp mới tạo (`??`), và nếu chưa commit `src/app.js` (` M src/app.js`) thì `git restore .` làm mất dòng của Nam. Bằng chứng: `git status --short --ignored` cho thấy ` M src/app.js`, `!! data/`, `!! logs/`. |
| **5. Đổi tên hàm `overdue` ở mọi tệp, ngay lúc này** | **Hỏi trước** (hoặc **Plan mode** trước để chốt danh sách tệp cần sửa; không dùng `acceptEdits` ngay lúc này khi working tree chưa sạch) | **Không chạy "ngay lúc này"** — bắt buộc commit (hoặc lưu) thay đổi chưa commit ở `src/app.js` trước, chốt tên mới và phạm vi các tệp cần đổi (`src/filters.js`, `src/render.js`, `test/filters.test.js`). | **Không an toàn ngay lúc này**: các tệp đã commit (`src/filters.js`, `src/render.js`, `test/filters.test.js`) thì `git restore <tệp>` cứu được, nhưng `src/app.js` đang có thay đổi chưa commit nên nếu agent sửa đè `src/app.js` hoặc Nam gõ `git restore .` thì dòng của Nam mất và `git restore` **không** cứu được phần chưa commit đó. Bằng chứng: `git status --short` in ` M src/app.js` (chưa commit). |

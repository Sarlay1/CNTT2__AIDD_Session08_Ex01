# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: chờ duyệt
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự.
1. Xếp theo hạn, hạn sớm trước: `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc #1, #2, #5, #3, #6, #4. **Đề xuất, chờ chị Linh duyệt:** việc #4 chưa có hạn được xếp cuối.
2. Xếp theo hạn, hạn muộn trước: `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc #6, #3, #5, #2, #1, #4. **Đề xuất, chờ chị Linh duyệt:** việc #4 chưa có hạn vẫn xếp cuối.
3. Xếp theo tên: `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc #2, #1, #3, #5, #6, #4 (tên từ A đến Z).
4. Xếp tên Z đến A: `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, việc #4, #6, #5, #3, #1, #2. **Đề xuất, chờ chị Linh duyệt:** áp dụng quy ước dấu trừ để đảo cả kiểu xếp tên.
5. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, việc #1 đến #6 theo số việc.
6. Giá trị `sort` rỗng: `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400 `INVALID_QUERY`, thông báo tham số sort chỉ nhận due_date, -due_date, title hoặc -title.
7. Tham số sort lạ hoặc không hỗ trợ: `node scripts/try-request.js GET "/tasks?sort=due-date"` → HTTP 400 `INVALID_QUERY`, thông báo tham số sort chỉ nhận due_date, -due_date, title hoặc -title.
8. Viết hoa giá trị `sort`: `node scripts/try-request.js GET "/tasks?sort=DUE_DATE"` → HTTP 400 `INVALID_QUERY`, thông báo tham số sort chỉ nhận due_date, -due_date, title hoặc -title.
9. Khoảng trắng thừa quanh giá trị `sort` bị từ chối, không tự trim: `node scripts/try-request.js GET "/tasks?sort=%20due_date%20"` → HTTP 400 `INVALID_QUERY`, `{"error":{"code":"INVALID_QUERY","message":"Tham số sort chỉ nhận due_date, -due_date, title hoặc -title."}}`.
10. Tên tham số sai: `node scripts/try-request.js GET "/tasks?sorting=due_date"` → HTTP 400 `INVALID_QUERY`, thông báo không hỗ trợ tham số sorting.
11. Kết hợp sắp xếp và lọc: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, việc #2, #5, #3, #6, #4; thứ tự hết hạn trước, việc không có hạn xếp cuối.
12. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` dùng một tham số; dấu trừ có nghĩa xếp ngược (lời Hà).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).

## Quyết định đề xuất, chờ chị Linh duyệt
- `due_date` xếp hạn sớm trước; `-due_date` xếp hạn muộn trước. Việc không có hạn xếp cuối ở cả hai chiều.
- `title` xếp A đến Z; `-title` xếp Z đến A theo quy ước dấu trừ của Hà.
- Tham số `sort` chấp nhận `due_date`, `-due_date`, `title`, `-title`; giá trị khác, rỗng, viết hoa hoặc có khoảng trắng thừa trả 400 `INVALID_QUERY`.

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.

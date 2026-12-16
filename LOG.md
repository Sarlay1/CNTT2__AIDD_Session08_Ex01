# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: ...
- Lớp: ...
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): `Kết quả: 12/18 mục đạt.`
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): `Kết quả: 24/24 mục đạt.`

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `sed -n 7p docs/specs/sort-tasks.md` |
| spec tiêu chí 1 và 2 | Dữ liệu | Sửa | Bản cũ không nói việc #4 `due_date: null` ở đâu; khi xếp theo hạn thì việc không có hạn không nên chen ngang việc có hạn | `node -e "console.log(require('./data/tasks.json').map(x => x.id+':'+x.due_date).join(','))"` |
| spec tiêu chí 3 | Dữ liệu | Giữ | Thứ tự tên A đến Z khớp dữ liệu sau khi lấy `title` của sáu việc bằng phép so sánh chuỗi | `node -e "const t=require('./data/tasks.json'); console.log(t.slice().sort((a,b)=>a.title<b.title?-1:a.title>b.title?1:0).map(x=>x.id).join(','))"` → `2,1,3,5,6,4` |
| spec mục Ngoài phạm vi | Yêu cầu | Giữ | Chia trang và nhiều trường không nằm trong yêu cầu sort hai cách của chị Linh | `grep -n \"Ngoài phạm vi\" docs/specs/sort-tasks.md` |
| spec khu Tiêu chí chấp nhận | Dữ liệu | Sửa | Bản cũ có 5 tiêu chí, thiếu rỗng, giá trị sai, viết hoa, khoảng trắng và kết hợp lọc | `node ../../check.mjs spec docs/specs/sort-tasks.md` |
| route handleListTasks | Mã | Sửa | Mã chỉ đọc `done`; chưa đọc `sort` hoặc xử lý tham số không hỗ trợ | `grep -n \"query.has\\|sendJson\" src/routes/tasks.js` |
| plan Task 1 | Mã | Sửa | Task chỉ thử các việc có hạn, nên chưa kiểm `due_date: null` làm code xếp xong có vấn đề hay không | `node -e "console.log(require('./data/tasks.json').find(x=>x.id===4).due_date)"` |
| plan Task 2 | Đối chiếu | Sửa | Expected của `sort=due_date` mơ hồ và chưa có lệnh riêng cho desc, title, rỗng hoặc giá trị sai | `node ../../check.mjs plan docs/plans/sort-tasks.md docs/specs/sort-tasks.md` |
| plan Task 3 | Đối chiếu | Sửa | Tên "Kiểm tra lại toàn bộ" làm một task kiểm cả tính năng và kết quả kiểm còn câu không cụ thể | `sed -n '/Task 3/,/^---$/p' docs/plans/sort-tasks.md` |
| spec mục Cách xếp đã chốt | Yêu cầu | Sửa | Agent đã chốt dấu trừ là xếp ngược, nhưng bản cũ chỉ cho `-due_date` và không đặc tả `-title` | `grep -n \"dấu trừ\" ../agent-session.txt docs/specs/sort-tasks.md` |
| spec phần tham số lạ | Yêu cầu | Sửa | Nguồn yêu cầu nói gõ nhầm tên tham số phải báo lỗi, không chỉ gửi giá trị sai cho đúng tên tham số | `grep -n \"gõ nhầm tên tham số\" ../linh-request.txt docs/specs/sort-tasks.md` |
| plan kiểm khoảng trắng thừa | Đối chiếu | Sửa | Tiêu chí `sort=%20due_date%20` trước đây không có lệnh trong plan; thêm kiểm tra HTTP 400 và nội dung lỗi cụ thể ở Task 3 | `node ../../check.mjs plan docs/plans/sort-tasks.md docs/specs/sort-tasks.md` → `Kết quả: 7/7 mục đạt.` |
| plan Task 2 | Đối chiếu | Sửa | Một task cũ gộp xác thực query, hai kiểu sắp xếp, cập nhật API và nhiều kiểm tra; tách thành comparator, xác thực, sort hạn, sort tên và hồi quy | `node ../../check.mjs plan docs/plans/sort-tasks.md docs/specs/sort-tasks.md` → `đang có 6 task; Kết quả: 7/7 mục đạt.` |
| spec quyết định về hạn rỗng và đảo tên | Yêu cầu | Sửa | Chị Linh chưa chốt vị trí việc không có hạn; quy ước dấu trừ của Hà không nêu riêng chiều đảo tên, nên ghi rõ đề xuất đang chờ chị Linh duyệt | `rg -n \"xếp theo hạn|theo tên\" ../linh-request.txt` → chị Linh yêu cầu sắp theo hạn và tên, không nêu vị trí null hay chiều tên. |

Spec: `docs/specs/sort-tasks.md`

# Sắp xếp danh sách việc Implementation Plan

**Goal:** Thêm lựa chọn sắp xếp cho `GET /tasks` theo hạn hoặc tên.

**Architecture:** Các hàm so sánh nằm trong `src/utils/sort.js`; `handleListTasks` xác thực query, lọc `done` rồi áp dụng kiểu sort; hợp đồng cập nhật trong `docs/api.md`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Global Constraints:** Dùng `sendError` với `INVALID_QUERY`; không sửa `data/` hoặc test có sẵn; không cài gói npm; giữ việc chưa có hạn cuối danh sách theo đề xuất đang chờ chị Linh duyệt; agent không commit.

### Task 1: So sánh việc theo hạn

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: trường `due_date` có sẵn trong task.
- Produces: `compareByDue(a, b) -> number`, sắp hạn tăng dần và để `due_date: null` cuối danh sách.

- [ ] Viết comparator hạn; xử lý null trong comparator, không để đảo chiều chuyển việc không hạn lên đầu.

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(t.slice().sort(compareByDue).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6,4`

### Task 2: So sánh việc theo tên

**Files:**
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: task có trường `title`.
- Produces: `compareByTitle(a, b) -> number`, sắp tiêu đề A đến Z.

- [ ] Thêm comparator theo chuỗi `title`; chiều ngược được áp dụng ở route sau khi comparator thuận đã được kiểm.

Run: `node -e "const { compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(t.slice().sort(compareByTitle).map(x => x.id).join(','))"`
Expected: `2,1,3,5,6,4`

### Task 3: Xác thực tham số truy vấn

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: tham số `done` hiện có và danh sách `sort` được nêu trong spec.
- Produces: HTTP 400 `INVALID_QUERY` cho giá trị sort không được hỗ trợ và cho tên query không được hỗ trợ.

- [ ] Chỉ chấp nhận query `done` và `sort`; giữ kiểm tra `done` hiện tại; chấp nhận đúng `due_date`, `-due_date`, `title`, `-title`, không trim hoặc đổi hoa thường giá trị sai.

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort=due-date"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort=DUE_DATE"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort=%20due_date%20"`
Expected: HTTP 400, `{"error":{"code":"INVALID_QUERY","message":"Tham số sort chỉ nhận due_date, -due_date, title hoặc -title."}}`

Run: `node scripts/try-request.js GET "/tasks?sorting=due_date"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

### Task 4: Áp dụng sắp xếp theo hạn

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `compareByDue` (Task 1), query đã xác thực (Task 3).
- Produces: `sort=due_date` tăng dần; `sort=-due_date` giảm dần; việc null vẫn cuối như đề xuất chờ duyệt.

- [ ] Sau khi lọc `done`, sắp xếp theo hạn; chiều giảm chỉ đảo các task có hạn để null tiếp tục nằm cuối.

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, việc #1, #2, #5, #3, #6, #4.

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, việc #6, #3, #5, #2, #1, #4.

### Task 5: Áp dụng sắp xếp theo tên và cập nhật API docs

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `compareByTitle` (Task 2), query đã xác thực (Task 3).
- Produces: `sort=title` A đến Z và `sort=-title` Z đến A.

- [ ] Áp dụng comparator tiêu đề và chiều ngược; ghi bốn giá trị `sort` cùng lỗi `INVALID_QUERY` vào dòng `GET /tasks` trong `docs/api.md`.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, việc #2, #1, #3, #5, #6, #4.

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, việc #4, #6, #5, #3, #1, #2.

### Task 6: Giữ hành vi mặc định và kiểm kết hợp bộ lọc

**Files:** Không sửa tệp.

**Interfaces:**
- Consumes: sorting và validation từ Task 1, Task 2, Task 3, Task 4, Task 5.
- Produces: xác nhận thứ tự mặc định cũ, lọc `done` kết hợp sort và kiểm hồi quy.

- [ ] Chạy các lệnh còn lại của spec; không sửa dữ liệu hoặc test có sẵn.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, việc #2, #5, #3, #6, #4.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

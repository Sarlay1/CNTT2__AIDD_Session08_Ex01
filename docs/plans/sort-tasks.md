# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc.

**Architecture:** Thêm `src/utils/sort.js` chứa hàm so sánh theo hạn; `handleListTasks` đọc `sort` và xếp danh sách trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Viết hàm so sánh và xử lý không có hạn

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b) -> number`: âm nếu việc `a` có hạn trước việc `b`.

- [ ] **Step 1: Viết `compareByDue(a, b)` trong `src/utils/sort.js`**

So hai chuỗi `due_date` dạng YYYY-MM-DD bằng `localeCompare`. Trả kết quả sao cho việc `due_date: null` luôn đứng sau cả hai chiều xếp.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json').filter(x => x.due_date); console.log(t.sort(compareByDue).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6`

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(t.slice().sort(compareByDue).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6,4`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Thêm đọc tham số và kiểm lỗi vào GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `src/utils/sort.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `compareByDue` (Task 1).
- Produces: `GET /tasks?sort=...` như spec.

- [ ] **Step 1: Đọc `sort` trong `handleListTasks`, xếp theo hạn bằng `compareByDue`, xếp ngược khi có dấu trừ, xếp theo tên bằng phép so sánh chuỗi, xử lý các giá trị khác**
- [ ] **Step 2: Thêm `sort` vào dòng `GET /tasks` của `docs/api.md`**
- [ ] **Step 3: Kiểm tra giá trị hợp lệ và giá trị sai**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, việc trả về theo thứ tự `1,2,5,3,6,4`

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, việc trả về theo thứ tự `6,3,5,2,1,4`

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, việc trả về theo thứ tự `2,1,3,5,6,4`

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, việc trả về theo thứ tự `4,6,5,3,1,2`

Run: `node scripts/try-request.js GET "/tasks?sort=DUE_DATE"`
Expected: HTTP 400 và mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400 và mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort=due-date"`
Expected: HTTP 400 và mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sorting=due_date"`
Expected: HTTP 400 và mã lỗi `INVALID_QUERY`

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

### Task 3: Kiểm kết hợp tham số và giữ hành vi cũ

**Files:** không đổi tệp.

- [ ] **Step 1: Kiểm không gửi sort và kết hợp với lọc done**

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc trả về theo thứ tự `1,2,3,4,5,6`

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, việc trả về theo thứ tự `2,5,3,6,4`

- [ ] **Step 2: Chạy kiểm tra hồi quy**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

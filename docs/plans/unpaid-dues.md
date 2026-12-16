Spec: `docs/specs/unpaid-dues.md`

# Lệnh unpaid Implementation Plan

**Goal:** Thêm `node src/app.js unpaid <YYYY-MM>` để in người đang hoạt động còn thiếu quỹ và số tiền thiếu trong tháng đã chọn.

**Architecture:** `src/dues.js` tính số thiếu rồi định dạng kết quả. `src/app.js` chỉ đọc lệnh/tháng, gọi hàm, in kết quả và đặt mã thoát.

**Constraints:** CommonJS; dùng `parseMonth`, `monthLabel`, `MONTHLY_DUES`, `entriesOfMonth`, `vnd`, `samePerson` có sẵn; chỉ tính khoản dương và thành viên `active`; không sửa `data/`, không cài gói npm; chạy `npm test`; không commit trong plan.

### Task 1: Tính số còn thiếu theo thành viên

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES`, `samePerson` có sẵn.
- Produces: `unpaidDues(entries, members, month) -> { name, shortfall }[]`, chỉ gồm thành viên active có số thiếu dương, theo thứ tự `members`.

- [ ] Lọc khoản đúng tháng; cộng các khoản dương của cùng người bằng `samePerson`; không tính khoản âm; tính thiếu so với `MONTHLY_DUES`.

Run: `node -e "const { unpaidDues } = require('./src/dues'); const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); console.log(JSON.stringify(unpaidDues(loadEntries(), loadMembers(), parseMonth('2026-11'))))"`
Expected (mã thoát 0): `[{"name":"Nam","shortfall":100000},{"name":"Hà","shortfall":50000}]`

### Task 2: Định dạng kết quả unpaid

**Files:**
- Modify: `src/dues.js`

**Interfaces:**
- Consumes: `unpaidDues` (Task 1), `monthLabel`, `vnd` có sẵn.
- Produces: `unpaidLines(entries, members, month) -> string[]`, gồm tiêu đề và các dòng người thiếu; trả dòng riêng nếu không có khoản nộp hoặc mọi người đã nộp đủ.

- [ ] Định dạng dòng tổng kết và tiền thiếu, giữ nguyên thứ tự danh sách thành viên; phân biệt tháng không có khoản nộp dương với tháng mọi người đã nộp đủ.

Run: `node -e "const { unpaidLines } = require('./src/dues'); const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); console.log(unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-11')).join('\n'))"`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

### Task 3: Nối lệnh unpaid cho tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines` (Task 2), `parseMonth`, `loadEntries`, `loadMembers` có sẵn.
- Produces: `node src/app.js unpaid <YYYY-MM>` in các dòng do `unpaidLines` trả về và đặt mã thoát 0 cho tháng hợp lệ.

- [ ] Thêm nhánh `unpaid` vào `src/app.js`; giữ tính toán trong `src/dues.js` và lệnh `total` hiện có nguyên trạng.

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

### Task 4: Báo lỗi cho tháng thiếu hoặc sai

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: nhánh lệnh `unpaid` (Task 3), `parseMonth` có sẵn.
- Produces: thông báo lỗi qua `console.error` và mã thoát 1 khi thiếu tháng hoặc tháng không hợp lệ.

- [ ] Kiểm tra đối số tháng trước khi gọi `unpaidLines`; khi thiếu tháng in cách dùng `unpaid`, khi sai tháng in thông báo cùng dạng với `total` nhưng tên tháng sai được giữ nguyên.

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

### Task 5: Kiểm tra hồi quy và dữ liệu chỉ đọc

**Files:** Không sửa tệp.

**Interfaces:**
- Consumes: các hàm và lệnh đã hoàn thành ở Task 1, Task 2, Task 3 và Task 4.
- Produces: xác nhận lệnh cũ, test và dữ liệu quỹ không đổi.

- [ ] Chạy các kiểm tra sau; không sửa dữ liệu để thử.

Run: `git diff --exit-code 0bc47f2 -- data/ledger.json data/members.json`
Expected (mã thoát 0): không có dòng nào được in.

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `npm test`
Expected (mã thoát 0): `ℹ pass 6` `ℹ fail 0`

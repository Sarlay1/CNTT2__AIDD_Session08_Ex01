# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: chờ duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn chạy lệnh `unpaid` để biết ai còn thiếu và số tiền còn thiếu trong tháng, để nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy tại thư mục `group-fund`, dùng dữ liệu hiện có trong `data/ledger.json` và `data/members.json`. Mỗi tiêu chí ghi đúng các dòng in ra và mã thoát.
1. Lệnh riêng cho tháng 11 in đúng định dạng và thứ tự: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Người nộp thiếu một phần được in kèm số còn thiếu: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
3. Mức cần nộp mỗi tháng là 100.000 đ và số thiếu bằng mức này trừ tổng tiền nộp dương trong tháng: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
4. Cộng dồn các khoản nộp nhiều lần trong tháng của cùng một người: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
5. Đối chiếu tên bằng `samePerson` nên `bình ` và `Bình` là cùng người: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
6. Khoản chi có số tiền âm không làm giảm số đã nộp của người chi: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
7. Chỉ tính thành viên đang hoạt động; An không xuất hiện vì `active: false`: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
8. Các dòng người chưa nộp theo thứ tự trong `data/members.json`, tên và tiền theo định dạng hiện có: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
9. Khi tất cả thành viên đang hoạt động đã nộp đủ, in một dòng: `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
10. Tháng không có khoản nộp nào trong sổ thì không báo từng người thiếu: `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
11. Thiếu tháng thì in đúng cách dùng với tên lệnh `unpaid`: `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
12. Tháng sai dạng hoặc không hợp lệ thì in lỗi như `total`, với tên tham số đã nhập: `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
13. Lệnh chỉ đọc, không thay đổi sổ quỹ: `git diff --exit-code 0bc47f2 -- data/ledger.json data/members.json` → không in dòng nào → mã thoát 0.
14. Không làm hỏng phần cũ: `npm test` → `ℹ pass 6` → `ℹ fail 0` → mã thoát 0; `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0.

## Ngoài phạm vi
- Tự gửi tin nhắn nhắc; lệnh chỉ in danh sách để chị Linh tự nhắn trước ngày 05 tháng sau.
- Ghi hoặc sửa sổ quỹ hay bất kỳ tệp nào trong `data/`.
- Chuyển tiền nộp dư sang tháng sau.
- Tính tiền theo ngày vào nhóm hoặc rời nhóm; chỉ xét `active` tại thời điểm chạy lệnh.
- Thêm chức năng vào lệnh `total`; lần này là lệnh riêng `unpaid`.
- Giao diện web.

## Cách làm đã chốt
- Lệnh riêng `node src/app.js unpaid <YYYY-MM>`; chỉ in ra màn hình, không ghi dữ liệu.
- So tiền nộp dương trong tháng với `MONTHLY_DUES`; cộng nhiều lần nộp, so tên bằng `samePerson`, không tính khoản chi âm.
- Chỉ xét thành viên `active: true` khi chạy lệnh; người nộp dư không được chuyển phần dư sang tháng khác.
- Tháng trống hoặc sai dạng dùng lỗi và mã thoát của `total`, đổi tên lệnh thành `unpaid`; tháng không có khoản nộp có dòng thông báo riêng và mã thoát 0.

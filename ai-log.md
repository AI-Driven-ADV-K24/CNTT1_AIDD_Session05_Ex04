# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Tìm vì sao file quy ước .agents/rules/conventions.md không được Antigravity áp dụng ở hội thoại mới, đối chiếu màn hình "Lịch của tôi" với quy ước rồi sửa file quy ước để luôn có mặt ở mọi hội thoại.` | Agent đối chiếu tài liệu Rules của Antigravity, chỉ ra `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on` nên bị âm thầm bỏ qua; bổ sung frontmatter `trigger: always_on` và `description` vào đầu tệp. | Đọc trực tiếp `.agents/rules/conventions.md` sau sửa, đối chiếu với tài liệu `https://antigravity.google/docs/rules.md` và chụp ảnh màn hình trước khi sửa (`evidence/01-before-my-bookings.png`). |
| 2 | `Hãy sửa màn hình "Lịch của tôi" cho đúng toàn bộ quy ước của dự án.` (không dán lại nội dung quy ước) | Agent cập nhật `src/MyBookings.jsx`: thêm hàm `formatDate()` đổi `YYYY-MM-DD` sang `Thứ ..., dd/mm`, đổi dấu nối giờ sang en-dash `–` viết liền (`09:00–10:00`), thay `window.confirm()` bằng xác nhận ngay trên thẻ với nút `Chắc chắn hủy` và `Giữ lại`. | Chạy `npm run server` + `npm run dev`, mở `http://localhost:5190` → tab `Lịch của tôi`, kiểm tra trực quan (`evidence/02-after-my-bookings.png`), bấm `Hủy lịch` kiểm nút `Chắc chắn hủy` ngay trên thẻ không có popup (`evidence/03-after-cancel-confirm.png`), bấm `Chắc chắn hủy` xác nhận xóa lịch thành công (`evidence/04-after-cancelled.png`), và chạy `npm run build` qua không lỗi. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở phiên dựng màn hình "Lịch của tôi" ban đầu (trạng thái sẵn có của `ex04/app`), agent làm lệch 3 điểm so với `.agents/rules/conventions.md`: in ngày dạng ISO `2026-12-14` thay vì `Thứ Hai, 14/12`, in giờ dạng `09:00 - 10:00` (dấu gạch nối có khoảng trắng) thay vì `09:00–10:00` (dấu en-dash viết liền), và dùng `window.confirm()` thay vì nút `"Chắc chắn hủy"` ngay trên thẻ. Nguyên nhân gốc là `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on` nên quy tắc không được nạp vào ngữ cảnh.
- Phát hiện bằng cách nào: Mở ứng dụng tại `http://localhost:5190` (tab `Lịch của tôi`), chụp ảnh `evidence/01-before-my-bookings.png`, đọc trực tiếp `src/MyBookings.jsx` (dòng 33 và dòng 74) và đối chiếu từng dòng với `.agents/rules/conventions.md` cũng như tài liệu Rules của Antigravity.
- Đã xử lý và kiểm lại ra sao: Bổ sung YAML frontmatter `trigger: always_on` vào `.agents/rules/conventions.md`, sửa `src/MyBookings.jsx` đúng đủ 5 quy ước, xác minh lại trực tiếp trên trình duyệt qua 3 ảnh chụp sau sửa (`02-after-my-bookings.png`, `03-after-cancel-confirm.png`, `04-after-cancelled.png`) và chạy `npm run build` đạt không lỗi.

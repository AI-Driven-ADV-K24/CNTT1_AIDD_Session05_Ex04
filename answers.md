# Bài 04: File quy ước có mà như không

- **Họ tên:** Nguyễn Quang Anh
- **Lớp:** CNTT1
- **Dự án:** `ex04/app` (Ứng dụng đặt phòng họp)

---

## 1. Đối chiếu màn hình "Lịch của tôi" (trước khi sửa) với `.agents/rules/conventions.md`

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14`, `2026-12-15` (chuỗi ISO thô) | `Thứ Hai, 14/12`, `Thứ Ba, 15/12` | `evidence/01-before-my-bookings.png`; `src/MyBookings.jsx` dòng 74 (`{booking.date}`) |
| 2 | Dạng giờ | `09:00 - 10:00`, `14:00 - 15:30` (dấu gạch nối `-` có khoảng trắng hai bên) | `09:00–10:00`, `14:00–15:30` (dấu gạch ngang en-dash `–`, viết liền không khoảng trắng) | `evidence/01-before-my-bookings.png`; `src/MyBookings.jsx` dòng 74 (`{booking.startTime} - {booking.endTime}`) |
| 3 | Hủy lịch (xác nhận ngay trên thẻ, không dùng `confirm()`) | Bấm `Hủy lịch` bật hộp thoại trình duyệt `window.confirm('Bạn có muốn hủy lịch này?')`, không có nút xác nhận trên thẻ | Bấm `Hủy lịch` hiện xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm nút `"Giữ lại"`), hoàn toàn không dùng `confirm()` | `evidence/01-before-my-bookings.png`; `src/MyBookings.jsx` dòng 33 (`window.confirm(...)`) |
| 4 | Danh sách hiển thị bằng thẻ, không dùng bảng | Đã hiển thị bằng thẻ `<article className="booking-card">` trong `.booking-list` (đạt) | Danh sách hiển thị bằng thẻ, không dùng bảng | `evidence/01-before-my-bookings.png`; `src/MyBookings.jsx` dòng 65–91 |
| 5 | Màu chính `#b3121b`, nút bo góc `8px` | Đã dùng `--primary: #b3121b` và `button { border-radius: 8px; }` (đạt) | Màu chính `#b3121b`, nút bo góc `8px` | `evidence/01-before-my-bookings.png`; `src/styles.css` dòng 2 và dòng 47 |

---

## 2. Nguyên nhân file quy ước không được áp dụng & cách sửa

### Nguyên nhân
Theo tài liệu chính thức **Rules** của Antigravity (`https://antigravity.google/docs/rules.md`):
- Các tệp độc lập `AGENTS.md` / `GEMINI.md` luôn tự động bật (`always_on`) và không bắt buộc có frontmatter.
- Ngược lại, **mọi tệp `.md` đặt trong thư mục `.agents/rules/` bắt buộc phải mở đầu bằng khối YAML frontmatter khai báo trường `trigger` hợp lệ** (`always_on`, `model_decision`, `glob`, hoặc `manual`).
- Nếu một tệp trong `.agents/rules/*.md` **thiếu YAML frontmatter** hoặc khai báo sai `trigger` (ví dụ `alwaysOn`), Antigravity sẽ **âm thầm bỏ qua (silently discards)** tệp quy tắc đó.

Tệp ban đầu `.agents/rules/conventions.md` bắt đầu thẳng bằng dòng `# Quy ước giao diện` và **không hề có khối YAML frontmatter** — do đó quy tắc không bao giờ được nạp tự động vào ngữ cảnh các hội thoại mới.

### Cách sửa `.agents/rules/conventions.md`
Thêm khối YAML frontmatter với `trigger: always_on` (và `description`) vào đầu tệp để quy ước tự động có mặt ở mọi hội thoại mà không cần nhắc lại:

```markdown
---
trigger: always_on
description: "Quy ước giao diện cho ứng dụng đặt phòng họp (màu sắc, nút, định dạng ngày giờ, danh sách thẻ, xác nhận hủy lịch trên thẻ)"
---

# Quy ước giao diện

- Màu chính #b3121b, nút bo góc 8px.
- Ngày hiển thị dạng "Thứ Hai, 14/12", giờ dạng "09:00–10:00".
- Danh sách hiển thị bằng thẻ, không dùng bảng.
- Hủy lịch xác nhận ngay trên thẻ bằng nút "Chắc chắn hủy", không dùng confirm().
```

---

## 3. Kiểm tra quy tắc đã nạp & đối chiếu lại màn hình sau khi sửa

### 3.1. Các quy tắc có mặt khi kích hoạt `trigger: always_on`
Sau khi bổ sung YAML frontmatter `trigger: always_on` cho `.agents/rules/conventions.md`, ở hội thoại mới mở trong thư mục workspace `ex04/app`, agent tự động nhận đủ 4 quy ước giao diện mà không cần dán nội dung:
1. Màu chính `#b3121b`, nút bo góc `8px`.
2. Ngày hiển thị dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
3. Danh sách hiển thị bằng thẻ, không dùng bảng.
4. Hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()`.

### 3.2. Kết quả kiểm tra lại màn hình "Lịch của tôi" sau khi sửa `src/MyBookings.jsx`

| STT | Điều cần kiểm | Trước khi sửa | Sau khi sửa | Kết quả & Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14`, `2026-12-15` | `Thứ Hai, 14/12`, `Thứ Ba, 15/12` | Đạt — `evidence/02-after-my-bookings.png` |
| 2 | Dạng giờ | `09:00 - 10:00`, `14:00 - 15:30` | `09:00–10:00`, `14:00–15:30` | Đạt — `evidence/02-after-my-bookings.png` |
| 3 | Hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | Bật `window.confirm()` | Bấm `Hủy lịch` hiện ngay 2 nút `"Chắc chắn hủy"` (màu `#b3121b`) và `"Giữ lại"` trên thẻ; bấm `"Chắc chắn hủy"` hủy lịch thành công, không có popup trình duyệt | Đạt — `evidence/03-after-cancel-confirm.png`, `evidence/04-after-cancelled.png` |
| 4 | Danh sách bằng thẻ, không dùng bảng | Thẻ `.booking-card` | Giữ nguyên thẻ `.booking-card` | Đạt — `evidence/02-after-my-bookings.png` |
| 5 | Màu chính `#b3121b`, nút bo góc `8px` | `#b3121b`, `8px` | Giữ nguyên `#b3121b`, `8px` (nút `"Chắc chắn hủy"` dùng `.btn-primary`) | Đạt — `evidence/03-after-cancel-confirm.png` |
| 6 | Build kiểm tra cú pháp | — | `npm run build` hoàn tất không lỗi (`vite build`, 31 modules) | Đạt |

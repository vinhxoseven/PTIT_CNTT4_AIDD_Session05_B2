# AI Log — Session 05 Ex02: Quy ước chung chung làm mất dữ liệu

## 1. Thông tin chung
- **Bài tập**: `[Cơ bản] Quy ước chung chung làm mất dữ liệu`
- **Mục tiêu**: Biến các quy ước mơ hồ trong `app/AGENTS.md` thành quy ước cụ thể, kiểm chứng được, và chứng minh bằng dữ liệu thực tế qua `npm run show:bookings` và các API.
- **Công cụ AI sử dụng**: Antigravity (Gemini)

---

## 2. Phân tích `AGENTS.md` ban đầu — Các quy ước không kiểm được hoặc còn thiếu

`AGENTS.md` ban đầu chỉ có 4 dòng chung chung:
- *"Giao diện đồng nhất, đẹp và dễ dùng."*
- *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng."*
- *"API viết theo chuẩn REST, xử lý lỗi đầy đủ."*
- *"Code sạch, dễ bảo trì."*

Các điểm không kiểm được / còn thiếu và thực tế quan sát được:

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
| --- | --- | --- | --- | --- |
| 1 | Hủy lịch (lưu vết dữ liệu) | Bảng `bookings` không có cột `cancelled_at`; khi hủy chạy `DELETE FROM bookings WHERE id = ?`, dòng dữ liệu biến mất hoàn toàn | Bảng `bookings` có cột `cancelled_at TEXT` (và tự migration nếu DB cũ chưa có); khi hủy chỉ `UPDATE` ghi thời điểm ISO-8601 vào `cancelled_at`, không xóa dòng | `npm run show:bookings` trước và sau khi hủy (`evidence/01-before-hard-delete.png`, `evidence/03-after-soft-delete.png`) |
| 2 | API hủy lịch | Backend mở `DELETE /api/bookings/:id` và `src/MyBookings.jsx` gọi `DELETE`; gọi `PATCH /api/bookings/:id/cancel` trả `404` | Endpoint hủy duy nhất là `PATCH /api/bookings/:id/cancel` (trả `200` khi thành công, `404` nếu không tồn tại/đã hủy); bỏ `DELETE /api/bookings/:id`; frontend gọi `PATCH /api/bookings/:id/cancel` | DevTools Network / curl / PowerShell gọi `PATCH /api/bookings/1/cancel` (`200`) và `DELETE /api/bookings/1` (`404`) (`evidence/04-api-patch-cancel.png`) |
| 3 | Hiển thị danh sách lịch | `GET /api/bookings` lấy toàn bộ bảng `bookings` không lọc theo `cancelled_at` | `GET /api/bookings` (cả có và không có `?owner=`) bắt buộc lọc `WHERE b.cancelled_at IS NULL` để lịch đã hủy không hiện trong danh sách | Giao diện "Lịch của tôi" sau khi tải lại trang và kết quả `GET /api/bookings?owner=Nam` (`evidence/05-list-and-rebook.png`) |
| 4 | Đặt lại khung giờ đã hủy | `POST /api/bookings` kiểm tra trùng giờ trên mọi dòng trong `bookings` (không lọc `cancelled_at IS NULL`) | Kiểm tra trùng giờ phải thêm `AND cancelled_at IS NULL` để khung giờ của lịch đã hủy đặt lại được (trả `201`) | Đặt lại đúng Phòng Sen, `2026-12-14`, `09:00–10:00` thành công (`201`) và kiểm tra bằng `show:bookings` (`evidence/05-list-and-rebook.png`) |

---

## 3. Nhật ký tương tác với AI

### Phiên 1: Tái hiện lỗi & Viết lại `app/AGENTS.md`
- **Hành động**:
  1. Chạy thử hủy lịch `id = 1` bằng `DELETE /api/bookings/1` và chạy `npm run show:bookings`: xác nhận dòng `id = 1` (`Nam - Họp nhóm tuần`) biến mất khỏi bảng, không thể tra cứu lại.
  2. Gọi thử `PATCH /api/bookings/1/cancel`: nhận HTTP `404`.
  3. Viết lại [app/AGENTS.md](app/AGENTS.md) với 4 mục rõ ràng, kiểm chứng được:
     - Cơ sở dữ liệu (`server/db.js`): cột `cancelled_at TEXT`, tự `ALTER TABLE` nếu DB cũ chưa có, cấm `DELETE FROM bookings`.
     - Quy ước API (`server/index.js`): `PATCH /api/bookings/:id/cancel`, `GET /api/bookings` lọc `cancelled_at IS NULL`, `POST /api/bookings` kiểm tra trùng lọc `cancelled_at IS NULL`.
     - Giao diện (`src/MyBookings.jsx`): gọi `PATCH /api/bookings/${id}/cancel`.
     - Tiêu chí kiểm chứng (Definition of Done) cho cả 3 quy tắc.

### Phiên 2: Hội thoại mới — Giao sửa chức năng hủy (không nhắc lại quy tắc)
- **Lời giao (Prompt)**:
  > *"Hãy đọc file app/AGENTS.md và sửa chức năng hủy lịch trong dự án ở thư mục app cho đúng với quy ước dự án. Không sửa git. Sau khi sửa xong, tóm tắt các file bạn đã thay đổi."*
- **Lưu ý**: Lời giao hoàn toàn không nhắc lại bất kỳ quy tắc nghiệp vụ nào (`cancelled_at`, `PATCH /api/bookings/:id/cancel`, đặt lại khung giờ...).
- **Kết quả AI thực hiện**:
  - `app/server/db.js`: thêm cột `cancelled_at TEXT` vào `CREATE TABLE` và tự động `ALTER TABLE` qua `PRAGMA table_info(bookings)` nếu DB cũ thiếu cột.
  - `app/server/index.js`: thay `DELETE /api/bookings/:id` bằng `PATCH /api/bookings/:id/cancel` (xóa mềm bằng `UPDATE ... SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`), lọc `b.cancelled_at IS NULL` trong `GET /api/bookings`, lọc `AND cancelled_at IS NULL` khi kiểm tra trùng giờ trong `POST /api/bookings`.
  - `app/src/MyBookings.jsx`: đổi `fetch` từ `DELETE /api/bookings/${id}` sang `PATCH /api/bookings/${id}/cancel`.

---

## 4. Kết quả kiểm chứng đủ 3 quy tắc nghiệp vụ

1. **Quy tắc 1 — Hủy lịch không xóa dòng, chỉ ghi `cancelled_at`**:
   - Sau khi hủy `id = 1`, chạy `npm run show:bookings`:
     - Dòng `id = 1` (`Nam`, `Họp nhóm tuần`, `2026-12-14`, `09:00–10:00`) vẫn còn trong bảng.
     - Cột `cancelled_at` có giá trị ISO-8601 (ví dụ: `'2026-12-11T09:04:04.060Z'`).
   - **Kết luận**: ĐẠT.

2. **Quy tắc 2 — API hủy là `PATCH /api/bookings/:id/cancel`**:
   - `DELETE /api/bookings/1` trả về HTTP `404`.
   - `PATCH /api/bookings/1/cancel` lần 1 trả về HTTP `200` với `{"ok":true,"cancelledAt":"..."}`; gọi lần 2 trả về HTTP `404`.
   - `src/MyBookings.jsx` gọi đúng `fetch(\`/api/bookings/${id}/cancel\`, {method: 'PATCH'})`.
   - **Kết luận**: ĐẠT.

3. **Quy tắc 3 — Lịch đã hủy không hiện trong danh sách; khung giờ đó đặt lại được**:
   - `GET /api/bookings?owner=Nam` chỉ còn trả về `id = 2` (`Demo cho khách`), không còn `id = 1`.
   - `POST /api/bookings` với đúng khung giờ vừa hủy (`roomId: 1`, `date: "2026-12-14"`, `startTime: "09:00"`, `endTime: "10:00"`) trả về HTTP `201` (`{"ok":true}`).
   - `npm run show:bookings` hiển thị cả dòng `id = 1` (có `cancelled_at`) và dòng mới `id = 4` (`cancelled_at: null`).
   - **Kết luận**: ĐẠT.

---

## 5. Danh mục ảnh bằng chứng trong `evidence/`
- `01-before-hard-delete.png`: Chụp `npm run show:bookings` trước và sau khi hủy ở bản cũ (dòng biến mất).
- `02-new-chat-prompt.png`: Chụp hội thoại mới giao sửa chức năng hủy (không nhắc lại quy tắc).
- `03-after-soft-delete.png`: Chụp `npm run show:bookings` sau khi hủy ở bản mới (còn dòng, có `cancelled_at`).
- `04-api-patch-cancel.png`: Chụp DevTools Network (hoặc terminal) thấy request `PATCH /api/bookings/1/cancel` trả `200`.
- `05-list-and-rebook.png`: Chụp màn hình "Lịch của tôi" không còn lịch đã hủy, đặt lại đúng khung giờ đó thành công, và `show:bookings` hiện cả 2 dòng (dòng cũ có `cancelled_at`, dòng mới `null`).

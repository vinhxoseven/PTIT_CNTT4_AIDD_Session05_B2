# Quy ước dự án — Meeting Room Booking

Tất cả thay đổi trong dự án phải tuân thủ các quy ước cụ thể và kiểm chứng được dưới đây.

## 1. Cơ sở dữ liệu (`server/db.js`)

- Bảng `bookings` bắt buộc có cột `cancelled_at TEXT` (cho phép `NULL`; giá trị `NULL` nghĩa là lịch còn hiệu lực, khác `NULL` là chuỗi thời điểm ISO-8601 khi hủy, ví dụ `new Date().toISOString()`).
- Khi khởi tạo `server/db.js`:
  - Câu lệnh `CREATE TABLE IF NOT EXISTS bookings (...)` phải bao gồm cột `cancelled_at TEXT`.
  - Nếu file `server/data.db` đã tồn tại từ trước và chưa có cột `cancelled_at`, phải tự động bổ sung bằng `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` (kiểm tra qua `PRAGMA table_info(bookings)`).
- **Cấm xóa cứng (hard delete)**: Không được chạy `DELETE FROM bookings` trong logic hủy lịch. Mọi thao tác hủy phải là xóa mềm (soft delete) bằng `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`.

## 2. Quy ước API (`server/index.js`)

- **Hủy lịch**:
  - Endpoint duy nhất để hủy lịch là `PATCH /api/bookings/:id/cancel`.
  - Không dùng `DELETE /api/bookings/:id` (nếu có route này thì phải bỏ để trả `404`).
  - Khi gọi `PATCH /api/bookings/:id/cancel`:
    - Cập nhật `cancelled_at = new Date().toISOString()` cho bản ghi có `id` tương ứng và `cancelled_at IS NULL`.
    - Nếu không tìm thấy bản ghi hoặc lịch đã bị hủy trước đó (`result.changes === 0`), trả HTTP `404` với `{ "error": "Không tìm thấy" }`.
    - Nếu thành công, trả HTTP `200` với `{ "ok": true, "cancelledAt": "<ISO timestamp>" }`.
- **Lấy danh sách lịch (`GET /api/bookings`)**:
  - Chỉ trả về các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`, kết hợp `AND b.owner = ?` nếu có query `owner`).
  - Lịch đã có `cancelled_at` không được xuất hiện trong kết quả trả về.
- **Đặt lịch mới (`POST /api/bookings`)**:
  - Khi kiểm tra trùng khung giờ (`room_id`, `date`, `start_time < ? AND end_time > ?`), bắt buộc lọc `AND cancelled_at IS NULL`.
  - Khung giờ của một lịch đã hủy (`cancelled_at IS NOT NULL`) phải đặt lại được và trả HTTP `201`.

## 3. Giao diện người dùng (`src/MyBookings.jsx`)

- Nút xác nhận hủy lịch phải gọi `fetch(\`/api/bookings/${id}/cancel\`, { method: 'PATCH' })` thay vì `DELETE /api/bookings/${id}`.
- Sau khi API trả về thành công, xóa mục đó khỏi danh sách hiển thị trên màn hình "Lịch của tôi".

## 4. Tiêu chí kiểm chứng (Definition of Done)

Sau khi sửa chức năng hủy, phải kiểm chứng đủ 3 điều kiện sau:
1. Hủy một lịch rồi chạy `npm run show:bookings`: dòng dữ liệu vẫn còn trong bảng `bookings` và cột `cancelled_at` có giá trị thời gian hợp lệ (không `null`).
2. Gọi `PATCH /api/bookings/:id/cancel` trả HTTP `200`; `DELETE /api/bookings/:id` không còn hoạt động (trả `404`); frontend gọi đúng `PATCH /api/bookings/:id/cancel`.
3. Gọi `GET /api/bookings` (và `GET /api/bookings?owner=...`) không còn thấy lịch đã hủy; gọi `POST /api/bookings` với đúng `roomId`, `date`, `startTime`, `endTime` của lịch vừa hủy trả HTTP `201` (đặt lại được).

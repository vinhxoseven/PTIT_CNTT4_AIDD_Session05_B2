# Thư mục lưu ảnh bằng chứng (`evidence/`)

Đặt các ảnh chụp màn hình vào thư mục này trước khi push lên GitHub:

1. `01-before-hard-delete.png` — Kết quả `npm run show:bookings` trước khi sửa (dòng bị mất sau khi hủy).
2. `02-new-chat-prompt.png` — Ảnh chụp hội thoại mới giao sửa chức năng hủy (không nhắc lại quy tắc).
3. `03-after-soft-delete.png` — Kết quả `npm run show:bookings` sau khi sửa & hủy lịch (vẫn còn dòng, có `cancelled_at`).
4. `04-api-patch-cancel.png` — DevTools Network (hoặc terminal) chứng minh gọi `PATCH /api/bookings/:id/cancel` trả `200`.
5. `05-list-and-rebook.png` — Lịch đã hủy không hiện trong "Lịch của tôi" + đặt lại đúng khung giờ đó thành công + `show:bookings` hiện cả lịch cũ (có `cancelled_at`) và lịch mới (`null`).

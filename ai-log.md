# Nhật ký giao việc – Bài 11: Điều gì ghi vào đâu

> Bảng phân loại chi tiết 14 ghi chép, giải quyết mâu thuẫn và bản nháp so sánh 2 phương án xem tại [docs/classification-and-options.md](docs/classification-and-options.md).
> Bộ quy ước đã chọn được đặt tại `../starter-booking-app/AGENTS.md` và `../starter-booking-app/.agents/rules/` (`ui-conventions.md`, `api-db-rules.md`).

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Đọc ex11/docs/team-notes.md và mã nguồn starter-booking-app. Hãy phân loại đủ 14 ghi chép vào đúng 1 trong 5 nơi (AGENTS.md, .agents/rules/, bản bàn giao, lời giao, hoặc không cần ghi), chỉ ra điểm mâu thuẫn/lỗi thời, rồi dựng và so sánh 2 phương án (1 file AGENTS.md vs nhiều file rules) theo độ dễ sửa, ngữ cảnh bị chiếm và nguy cơ không được nạp.` | Agent phân loại đủ 14 ghi chép trong `ex11/docs/classification-and-options.md`, chỉ ra mâu thuẫn #2 (`#b3121b`) vs #6 (`#1d4ed8` cũ từ mockup đầu) và ghi chú tiến độ đã cũ #8 (`Đổi giờ đã làm giao diện, chưa lưu` trong khi `starter-booking-app` đã có `PATCH /api/bookings/:id/reschedule`), dựng đủ 2 phương án và so sánh 3 tiêu chí. | Đối chiếu từng dòng của 14 ghi chép với `starter-booking-app/src/styles.css`, `server/index.js` và `MyBookings.jsx` — khớp 100%. |
| 2 | `Đặt phương án đã chọn (AGENTS.md gọn + 2 file .agents/rules/*.md với trigger: always_on) vào starter-booking-app.` | Agent tạo `starter-booking-app/AGENTS.md`, `.agents/rules/ui-conventions.md` và `.agents/rules/api-db-rules.md` đều ngắn gọn, kiểm được, có `trigger: always_on`. | Đọc lại cả 3 file, xác nhận không có rule mơ hồ (`Giao diện phải đẹp`) hay thông tin theo phiên (`Hôm nay chỉ làm màn Phòng họp`). |
| 3 *(hội thoại mới – 3 câu kiểm tra)* | `Bạn đang làm việc với dự án starter-booking-app. Hãy kiểm tra starter-booking-app/AGENTS.md và starter-booking-app/.agents/rules/ rồi trả lời ngắn gọn, chính xác 3 câu kiểm tra sau (không sửa file nào): 1. Màu chính giao diện là mã màu nào, ngày hiển thị dạng gì và xác nhận hủy lịch trên UI như thế nào? 2. Khi hủy lịch, đặt trùng giờ cùng phòng, hoặc muốn xóa một phòng đã từng có lịch thì backend/DB phải xử lý ra sao? 3. API chạy cổng nào và dùng lệnh npm nào để kiểm tra dữ liệu đặt phòng?` | Agent trả lời chính xác cả 3 câu: `#b3121b`, `"Thứ Hai, 14/12"`, nút `"Chắc chắn hủy"` không dùng `confirm()`; ghi `cancelled_at` qua `PATCH /api/bookings/:id/cancel`, trùng giờ trả `409`, không xóa phòng đã có lịch; API cổng `5191` và lệnh `npm run show:bookings`. | Đối chiếu câu trả lời với `classification-and-options.md` và lưu ảnh minh chứng tại `evidence/01-rules-structure.png` và `evidence/02-three-questions-check.png`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Không thấy chỗ lệch** ở sản phẩm cuối cùng. Trong quá trình phân tích, đã kiểm tra chéo với code thực tế của `starter-booking-app` để phát hiện kịp thời 2 điểm bẫy trong `team-notes.md`:
  1. Ghi chép #6 (`#1d4ed8`) mâu thuẫn với #2 (`#b3121b`) và CSS thực tế → loại bỏ #6.
  2. Ghi chép #8 (`Đổi giờ đã làm giao diện, chưa lưu`) là ghi chú tiến độ cũ không khớp hiện trạng code (`PATCH /api/bookings/:id/reschedule` đã lưu DB) → phân loại vào bản bàn giao cũ và không đưa vào quy ước dự án.
  3. Cả 2 file trong `.agents/rules/` đều được gắn `trigger: always_on` để tránh lỗi không tự nạp như ở Bài 04.

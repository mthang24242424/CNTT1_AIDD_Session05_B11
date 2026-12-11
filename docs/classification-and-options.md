# Phân tích & Phương án quy ước – Bài 11

## 1. Phân loại 14 ghi chép từ `team-notes.md`

| STT | Ghi chép gốc | Phân loại (1 nơi duy nhất) | Lý do | Xử lý mâu thuẫn / ghi chú cũ |
|---|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Thông tin nền tảng kỹ thuật chung toàn dự án, ngắn gọn, ít đổi. | Giữ. |
| 2 | Màu chính #b3121b. | `.agents/rules/` (`ui-conventions.md`) | Quy ước UI cụ thể, kiểm tra được bằng CSS (`--primary: #b3121b`). | **Mâu thuẫn với #6**: kiểm tra `src/styles.css` đang dùng `#b3121b` → chọn #2, bỏ #6. |
| 3 | Giao diện phải đẹp. | Không cần ghi | Mơ hồ, chủ quan, không kiểm được đúng/sai. | Bỏ; thay bằng các quy ước cụ thể (#2, #7, #9). |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | Lời giao | Phạm vi công việc theo từng buổi/từng task, không phải quy ước lâu dài. | Chỉ đưa vào prompt khi giao đúng task đó. |
| 5 | Hủy lịch không xóa dòng, ghi cancelled_at. | `.agents/rules/` (`api-db-rules.md`) | Quy tắc dữ liệu cốt lõi, kiểm được qua `npm run show:bookings`. | Giữ. |
| 6 | Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu). | Không cần ghi | Bản ghi đã lỗi thời từ mockup đầu và mâu thuẫn trực tiếp với #2. | Loại bỏ để tránh agent tô nhầm màu xanh. |
| 7 | Ngày hiển thị dạng "Thứ Hai, 14/12". | `.agents/rules/` (`ui-conventions.md`) | Quy ước định dạng hiển thị cụ thể, kiểm được trên DOM. | Giữ. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | Bản bàn giao | Trạng thái tiến độ dở dang tại một thời điểm (không phải quy tắc cố định). | Đối chiếu `starter-booking-app`: API `PATCH /api/bookings/:id/reschedule` và lưu trên `MyBookings.jsx` thực tế **đã làm xong**, nên không đưa vào quy ước dự án. |
| 9 | Không dùng hộp confirm(). | `.agents/rules/` (`ui-conventions.md`) | Ràng buộc UX cụ thể, kiểm được khi bấm nút hủy. | Giữ (kèm nút `"Chắc chắn hủy"` trên thẻ). |
| 10 | Cổng API là 5191. | `AGENTS.md` | Cấu hình chạy/proxy của toàn repo (`server/index.js` và `vite.config.js`). | Giữ. |
| 11 | Nam thích trả lời bằng tiếng Việt. | Lời giao | Sở thích cá nhân của một thành viên (Nam), không phải quy ước kỹ thuật chung của mã nguồn cho mọi thành viên. | Ghi trong prompt/cài đặt cá nhân của Nam khi cần, không nhét vào rules dự án. |
| 12 | Trùng giờ cùng phòng thì trả mã 409. | `.agents/rules/` (`api-db-rules.md`) | Hợp đồng API cụ thể, kiểm được bằng HTTP status code `409`. | Giữ. |
| 13 | Không được xóa phòng đã từng có lịch. | `.agents/rules/` (`api-db-rules.md`) | Ràng buộc toàn vẹn dữ liệu (FK `bookings.room_id`), kiểm được khi thêm API xóa phòng. | Giữ. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | Bản bàn giao | Việc cần làm tiếp theo trong phiên làm việc sau, sẽ hết hạn sau khi kiểm xong. | Ghi vào tài liệu bàn giao phiên, không ghi vào `AGENTS.md` hay `.agents/rules/`. |

---

## 2. Hai phương án dựng quy ước & So sánh

### Phương án A: Một file `AGENTS.md` duy nhất

```markdown
# Quy ước dự án đặt phòng họp

- Công nghệ: React + Vite (cổng 5190), API Node.js + SQLite (cổng 5191), xem DB bằng `npm run show:bookings`.
- Màu chính `#b3121b`, nút bo góc `8px`; ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
- Danh sách lịch dạng thẻ, không dùng bảng; hủy lịch xác nhận trên thẻ bằng `"Chắc chắn hủy"`, không dùng `confirm()`.
- Hủy lịch không xóa dòng, chỉ ghi `cancelled_at` qua `PATCH /api/bookings/:id/cancel`.
- Trùng giờ cùng phòng trả HTTP `409`; không được xóa phòng đã từng có lịch.
```

### Phương án B: `AGENTS.md` gọn + Nhiều file trong `.agents/rules/`

- `AGENTS.md`: Tech stack (`React + Vite`), cổng API `5191`, lệnh `npm run show:bookings`.
- `.agents/rules/ui-conventions.md` (`trigger: always_on`): Màu `#b3121b`, định dạng ngày `"Thứ Hai, 14/12"`, không dùng `confirm()`.
- `.agents/rules/api-db-rules.md` (`trigger: always_on`): Soft-delete `cancelled_at`, trùng giờ trả `409`, không xóa phòng đã có lịch.

### Bảng so sánh 2 phương án

| Tiêu chí | Phương án A (1 file `AGENTS.md`) | Phương án B (`AGENTS.md` + nhiều file `.agents/rules/*.md`) |
|---|---|---|
| **Độ dễ sửa** | Tập trung 1 chỗ khi dự án còn nhỏ; nhưng khi dự án phình to sẽ dài, dễ lẫn UI với Backend. | Tách rõ theo mảng (`ui-conventions.md`, `api-db-rules.md`), người phụ trách FE/BE sửa phần mình không ảnh hưởng nhau. |
| **Ngữ cảnh bị chiếm** | Luôn nạp toàn bộ quy ước trong 1 lần (~10–15 dòng với dự án nhỏ). | Nếu gắn `trigger: always_on` thì dung lượng tương đương Phương án A (nhỉnh hơn vài dòng YAML frontmatter); nếu sau này dự án lớn hơn có thể chuyển từng file sang `glob` để giảm token ngữ cảnh. |
| **Nguy cơ không được nạp** | Rất thấp (Antigravity luôn nạp `AGENTS.md` từ thư mục dự án). | Thấp nếu đặt đúng `trigger: always_on`; **cao** nếu quên frontmatter `trigger: always_on` (như lỗi ở Bài 04) hoặc đặt `glob` quá hẹp khiến hội thoại hỏi tổng quan không khớp. |

### Phương án đã chọn cho `starter-booking-app`

Chọn **Phương án B** với `trigger: always_on` cho cả 2 file trong `.agents/rules/` kết hợp `AGENTS.md` gọn tại `starter-booking-app/`:
- Tách sạch thông tin nền (`AGENTS.md`) với quy ước UI (`ui-conventions.md`) và quy ước Backend/DB (`api-db-rules.md`) để dễ mở rộng và dễ sửa về sau.
- Tổng dung lượng rất ngắn (< 20 dòng nội dung) nên dùng `trigger: always_on` không gây tốn ngữ cảnh mà đảm bảo **không bị rơi quy ước** khi thành viên mới mở hội thoại bất kỳ.

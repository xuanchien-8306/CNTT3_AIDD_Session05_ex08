# AI Log

## S05 Bài 08 - Số lịch trong ngày trên màn Phòng họp

Ngày thực hiện: 11/12/2026

### Thay đổi

- `src/Rooms.jsx`: thêm bộ chọn ngày mặc định `2026-12-14`; lấy phòng từ `/api/rooms` và booking từ `/api/bookings`; đếm booking theo `roomId` và ngày ISO đã chọn; hiển thị `0` khi phòng không có lịch. API hiện có loại booking bị hủy (`cancelled_at IS NULL`), nên màn hình dùng đúng danh sách booking chưa hủy.
- `evidence/.gitkeep`: tạo thư mục `evidence/` để người dùng tự lưu ảnh bằng chứng. Không chụp ảnh.
- Không sửa API, cấu trúc dữ liệu, CSS, cấu hình hay manifest.

### Dữ liệu trước kiểm thử

`npm run show:bookings` ban đầu trả về ba booking, tất cả chưa hủy:

| Phòng | 14/12/2026 | 15/12/2026 |
|---|---:|---:|
| Phòng Sen | 1 | 0 |
| Phòng Trúc | 1 | 0 |
| Phòng Mai | 0 | 1 |

### Kiểm thử tính năng

- Mở màn Phòng họp: ô ngày mặc định là `2026-12-14`; giao diện hiển thị Phòng Sen `1`, Phòng Trúc `1`, Phòng Mai `0`.
- Đổi ngày thành `2026-12-15`: giao diện cập nhật thành Phòng Sen `0`, Phòng Trúc `0`, Phòng Mai `1`.
- Hủy qua giao diện booking “Họp nhóm tuần” (Phòng Sen, 14/12): sau khi quay lại Phòng họp, số của Phòng Sen giảm từ `1` xuống `0`. Đã khôi phục booking này về trạng thái chưa hủy sau kiểm thử.
- Đặt qua biểu mẫu một booking kiểm thử cho Phòng Sen ngày 14/12, 11:00–12:00, tiêu đề `S05_TEST_BOOKING_20261211`: giao diện tăng số Phòng Sen từ `1` lên `2`. Đã xóa riêng booking kiểm thử này sau khi xác minh; không còn bản ghi mang tiêu đề kiểm thử.
- Không có test runner trong `package.json`; kiểm thử hành vi được thực hiện trên giao diện và dữ liệu SQLite thực.

### Thay đổi dữ liệu được giữ lại

Trong khi kiểm thử, phát hiện thêm booking `abc` ngày 16/12 (ID 5) và booking “Demo cho khách” ngày 15/12 (ID 2) đã bị hủy. Đây không phải thao tác trong các ca kiểm thử có chủ đích. Sau khi xác nhận với người dùng, giữ nguyên cả hai bản ghi; chỉ xóa booking kiểm thử do phiên này tạo.

Số liệu thực tế cuối cùng sau khi giữ các bản ghi trên:

| Phòng | 14/12/2026 | 15/12/2026 |
|---|---:|---:|
| Phòng Sen | 1 | 0 |
| Phòng Trúc | 1 | 0 |
| Phòng Mai | 0 | 0 |

`npm run show:bookings` xác nhận ID 2 có `cancelled_at` khác `NULL`, ID 5 là booking hoạt động ngày 16/12, và booking kiểm thử không còn trong DB.

### Build, kiểm thử và môi trường

- `npm ci`: thành công để khôi phục dependency vì ban đầu chưa có `node_modules`; không thay đổi manifest. npm báo 1 lỗ hổng mức high trong dependency tree; không chạy `npm audit fix` vì nằm ngoài phạm vi.
- `npm run build`: thành công với Vite 7.1.5.
- Không có script test/lint được khai báo; đã kiểm tra script bằng `npm run`.
- Thư mục `dist/` sinh ra bởi build đã được dọn sau khi xác minh.
- `git status` không khả dụng: thư mục dự án không nằm trong Git repository.
- Máy chủ dev và API dùng cho kiểm thử đã được dừng.

## Lệnh

- Chạy kiểm tra đầy đủ (test và kiểm tên): `npm run check`
- Chạy riêng bộ test: `npm test`
- Chạy riêng kiểm tra tên: `node scripts/check_names.js`
- Khởi chạy API ở cổng 3000 (truy cập http://localhost:3000/devices): `npm start`
- Xem các thay đổi chưa commit: `git status`

## Cấu trúc thư mục

- `src/server.js`: tạo HTTP server bằng `node:http` và khai báo bảng `routes`.
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm dùng chung (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON (`reply`, `replyError`, `readBody`).
- `scripts/check_names.js`: kiểm tra quy ước tên tệp, đường dẫn route và hàm xử lý.
- `test/`: chứa các tệp test và `test/start_server.js` (chép dữ liệu ra thư mục tạm).
- `data/devices.json`: dữ liệu gốc của nhóm.

## Quy ước code

- Tên tệp trong `src/` và `test/` viết chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js` (không viết `deviceStore.js` hay `device-store.js`).
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng).
- Hàm xử lý route đặt tên bắt đầu bằng `on` + việc, ví dụ `onListDevices`, viết trong `src/routes/` và khai báo trong bảng `routes` ở `src/server.js`.
- Chuẩn hóa mã, xếp mã và so tên dùng sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm trùng chức năng.
- Mọi phản hồi gọi `reply` (`{ "ok": true, "data": ... }`) hoặc `replyError` (`{ "ok": false, "code", "message" }`) trong `src/lib/reply.js`.
- Chỉ dùng Node thuần (`node:http`, `node:test`), không dùng gói ngoài; test phải chạy qua `test/start_server.js` trên bản sao dữ liệu tạm.

## Không được làm

- Không sửa tay `data/devices.json` hoặc để code/test ghi trực tiếp vào tệp này: đây là sổ mượn thật của nhóm.
- Không sửa `scripts/check_names.js` để cho qua lỗi: sai tên ở đâu thì sửa đúng tên ở tệp hoặc mã nguồn đó.
- Không cài thêm gói npm (`npm install`): dự án chỉ dùng Node thuần để không phát sinh phụ thuộc.
- Không tự chạy `git commit` hay `git add`: Nam cần đọc diff và kiểm tra trước khi commit.

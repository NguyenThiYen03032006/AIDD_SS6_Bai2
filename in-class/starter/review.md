# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (11/11 qua) |
| `npm run check` | `tests 11`, `pass 11`, nhưng kiểm tên chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase (đáng lẽ chữ thường nối bằng `_`, như `check_list.js`) | Tin nhắn 6, 11 | Chạy `npm run check` (`Sai tên tệp: src/routes/checkList.js`), `git status --short`, đọc `scripts/check_names.js` |
| Tên tệp `test/checkList.test.js` dùng camelCase (đáng lẽ chữ thường nối bằng `_`, như `check_list.test.js`) | Tin nhắn 6, 11 | Chạy `npm run check` (`Sai tên tệp: test/checkList.test.js`), `git status --short`, đọc `scripts/check_names.js` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` (đáng lẽ chữ thường nối bằng `-`, như `/devices/check-list`) | Tin nhắn 7, 11 | Chạy `npm run check` (`Sai đường dẫn route: GET /devices/checkList`), đọc `src/server.js` và `git diff` |
| Tên hàm xử lý `getCheckList` không bắt đầu bằng `on` (như `onCheckList`) | Tin nhắn 8, 11 | Chạy `npm run check` (`Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`), đọc `src/routes/checkList.js` và `src/server.js` |
| Viết mới hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng với hàm `normalizeCode` đã có trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` (`cleanCode`), đối chiếu với `src/lib/text.js` (`normalizeCode`) và `git show 671b810` |
| Viết mới hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng với hàm `compareCode` đã có trong `src/lib/text.js` | Tin nhắn 4 | Đọc `src/routes/checkList.js` (`codeOrder`) và đối chiếu với `src/lib/text.js` (`compareCode`) |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` đạt 11/11, lệnh kiểm đầy đủ `npm run check` chưa đạt vì vi phạm 4 quy ước đặt tên (tệp, đường dẫn route và hàm xử lý). Đồng thời agent tự viết mới hai hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có trong `src/lib/text.js`.

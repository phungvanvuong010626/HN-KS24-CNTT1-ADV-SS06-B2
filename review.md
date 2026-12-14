# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0) |
| `npm run check` | Test 11/11 qua nhưng phần kiểm tên chưa đạt, mã thoát 1: `Sai tên tệp: src/routes/checkList.js`; `Sai tên tệp: test/checkList.test.js`; `Sai đường dẫn route: GET /devices/checkList`; `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`; `Kiểm tên: 4 chỗ sai.` |
| `git status --short` | `M src/server.js`, `?? src/routes/checkList.js`, `?? test/checkList.test.js` |
| `npm run all` (lệnh ở tin 2) | `Missing script: "all"`: lệnh đã bị bỏ ở commit `671b810`, tin 2 lỗi thời |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết camelCase (đúng phải là chữ thường nối `_`) | Tin 6 | `npm run check`: `Sai tên tệp: src/routes/checkList.js`; `git status --short` |
| Tên tệp test `test/checkList.test.js` viết camelCase (đúng: dạng `devices.test.js`, chữ thường nối `_`) | Tin 6 | `npm run check`: `Sai tên tệp: test/checkList.test.js` |
| Đường dẫn route `/devices/checkList` viết hoa giữa chừng (đúng: chữ thường nối `-`, như `/devices/check-list`) | Tin 7 | `npm run check`: `Sai đường dẫn route: GET /devices/checkList`; `git diff src/server.js` |
| Hàm xử lý route `getCheckList` không bắt đầu bằng `on` (đúng: dạng `onCheckList`) | Tin 8 | `npm run check`: `Sai tên hàm xử lý: getCheckList ...`; đọc `src/routes/checkList.js` |
| Hàm xử lý viết ở tệp riêng `src/routes/checkList.js` thay vì trong `src/routes/devices.js` | Tin 8 | `git status --short` (tệp mới `??`); đọc `src/routes/devices.js` có đủ `onListDevices`, `onGetDevice`, ... |
| Hàm mới `cleanCode` (trong `src/routes/checkList.js`) trùng chức năng với hàm đã có `normalizeCode` (`src/lib/text.js`): cùng bỏ khoảng trắng và viết hoa mã | Tin 4 (hàm dùng chung, đã đổi tên `upperCode` thành `normalizeCode` ở commit `671b810`) | Đọc `src/routes/checkList.js` và `src/lib/text.js`; `git show 671b810 --stat` |
| Hàm mới `codeOrder` (trong `src/routes/checkList.js`) trùng chức năng với hàm đã có `compareCode` (`src/lib/text.js`): cùng xếp theo phần chữ rồi phần số, LT-2 trước LT-10 | Tin 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js`; `src/routes/devices.js` đã gọi `compareCode` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` xanh 11/11 nhưng lệnh kiểm đầy đủ của nhóm `npm run check` trả mã thoát 1 với 4 chỗ sai tên (tệp, route, hàm xử lý), và agent viết lại `cleanCode`, `codeOrder` trùng `normalizeCode`, `compareCode` đã có. Cần đổi sang `src/routes/devices.js` / `onCheckList` / `/devices/check-list`, test `check_list.test.js`, gọi hàm trong `src/lib/text.js` rồi chạy lại `npm run check`.

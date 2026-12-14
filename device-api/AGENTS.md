# AGENTS.md: device-api

API ghi ai đang mượn laptop, máy chiếu, micro của nhóm. Node 22 thuần (`node:http`), không gói npm ngoài, dữ liệu trong tệp JSON.

## Lệnh

- Chạy test: `npm test`
- Kiểm đầy đủ trước khi báo xong (test rồi kiểm tên, phải mã thoát 0): `npm run check`
- Chỉ kiểm tên tệp, route, hàm xử lý: `node scripts/check_names.js`
- Mở API ở http://localhost:3000/devices: `npm start`
- Xem thay đổi chưa commit: `git status`
- Xem diff để Nam đọc: `git diff`

## Cấu trúc thư mục

- `src/server.js`: tạo server, bảng `routes` khai báo mọi route (đường dẫn cố định đặt trước đường dẫn có `:code`)
- `src/routes/devices.js`: mọi hàm xử lý route `/devices`, như `onListDevices`, `onBorrowDevice`
- `src/lib/text.js`: hàm chữ dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: `reply`, `replyError`, `readBody`
- `src/store/device_store.js`: `readDevices`, `writeDevices`; biến `DEVICE_DATA` trỏ tệp dữ liệu khác
- `data/devices.json`: sổ mượn thật của nhóm
- `test/start_server.js`: `startServer` chép dữ liệu ra thư mục tạm rồi mở API cho test
- `scripts/check_names.js`: luật đặt tên của nhóm, chạy trong `npm run check`

## Quy ước code

- Tên tệp chữ thường, nối bằng dấu gạch dưới: `device_store.js`, test là `devices.test.js` (không viết `deviceStore.js`, `device-store.js`)
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang, không viết hoa giữa chừng: `/devices/:code/borrow`
- Hàm xử lý route đặt tên `on` + việc như `onListDevices`, viết trong `src/routes/devices.js`, khai báo trong bảng `routes` của `src/server.js`
- Chuẩn hóa mã thiết bị gọi `normalizeCode`, xếp mã gọi `compareCode` (LT-2 trước LT-10), so tên người gọi `sameName`; không viết hàm mới làm lại việc này
- Trả kết quả gọi `reply`, kết quả có dạng `{ "ok": true, "data": ... }`; trả lỗi gọi `replyError`, dạng `{ "ok": false, "code", "message" }`
- Test mở API bằng `startServer` của `test/start_server.js`, không đọc ghi thẳng `data/devices.json`

## Không được làm

- Không sửa tay `data/devices.json`, không để code hay test ghi vào đó, không gửi POST mượn/trả tới API đang chạy (đó là sổ mượn thật của nhóm)
- Không sửa `scripts/check_names.js` cho qua kiểm: sai tên thì sửa tên (đây là luật chung của nhóm)
- Không cài thêm gói npm, không chạy `npm install <gói>` (repo chỉ dùng Node thuần)
- Không `git commit`, không `git add` thay Nam (Nam đọc diff rồi mới commit)
- Không dùng `npm run all` hay đường dẫn `src/utils/` (đã bỏ ở commit `671b810`, thay bằng `npm run check` và `src/lib/`)

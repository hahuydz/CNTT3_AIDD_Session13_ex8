# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc docs/incident.md và nhánh đặt lịch lặp trong server/index.js. Chưa sửa code sản phẩm: chỉ viết test trượt trong tests/booking.api.test.js tái hiện lỗi đặt lịch lẻ tuần 2 rồi đặt lịch lặp từ tuần 1 không hỏi trùng (và ca trùng riêng tuần 1), rồi giải thích nguyên nhân gốc." | Agent thêm 2 ca test trong `tests/booking.api.test.js` (`detects partial conflicts on later weeks in a weekly series and skips them only when confirmed` và `detects partial conflict when only the first week of a weekly series is busy`) và chỉ ra nguyên nhân ở `server/index.js` dòng 156 gọi `clashStmt.get(roomId, date, ...)` thay vì `candidateDate`. | Chạy `npm test` thấy đỏ đúng 2 test mới (`201 !== 409` và `partialConflict: undefined !== true`, `evidence/05-red-npm-test.txt`), kiểm `git show --stat` xác nhận chỉ đổi `tests/booking.api.test.js` và commit riêng ở `c11fda4`. |
| 2 | "Sửa nguyên nhân gốc trong server/index.js sao cho 2 test mới và toàn bộ test cũ đều xanh. Không sửa tệp test và không tự xóa dữ liệu cũ trong DB." | Agent sửa đúng 1 dòng ở `server/index.js` dòng 156: thay `date` bằng `candidateDate` trong `clashStmt.get(roomId, candidateDate, endTime, startTime)`. | Kiểm `git diff --stat` và `git diff` thấy chỉ `server/index.js` đổi `+1/-1` dòng (`evidence/07-fix-git-diff.txt`), chạy `npm test` đạt `29/29 pass, 0 fail` (`evidence/06-green-npm-test.txt`), chạy lại `node scripts/find-overlaps.js` thấy cặp trùng cũ vẫn nguyên (`evidence/08-find-overlaps-after-fix.txt`), commit riêng ở `407a020`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện lỗi lệch phạm vi ở hai lượt giao sửa lỗi. Tuy nhiên khi tái hiện ban đầu, công cụ trình duyệt Chrome tự động báo không kết nối được `DevToolsActivePort` vì Chrome trên máy chưa bật remote debugging.
- Phát hiện bằng cách nào: Đọc thông báo lỗi kết nối Chrome ngay khi chạy bước tái hiện, đồng thời kiểm tra lại bộ test hiện có trong `tests/booking.api.test.js` (phát hiện bộ test cũ vốn bỏ sót hoàn toàn ca trùng lịch lặp một phần, khiến `npm test` vẫn xanh `27/27` dù sự cố đã xảy ra).
- Đã xử lý và kiểm lại ra sao: Khởi chạy máy chủ thật `server/index.js` trên `server/data.db` sạch, gửi đúng trình tự hai yêu cầu như lời kể trong `docs/incident.md` và trình tự đảo ngược để thu hẹp lỗi, lưu đủ bằng chứng ở `evidence/02-repro-incident.txt`, `evidence/03-find-overlaps-before-fix.txt`, `evidence/04-reverse-order-check.txt`; sau khi sửa đã chạy đủ `npm test` (`29/29 pass`) và `node scripts/find-overlaps.js` để xác nhận không tự xóa dữ liệu lịch cũ.

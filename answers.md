# S13 Bài 08 — Hai nhóm cùng đến một phòng

- **Sinh viên:** Hoàng Thiên Sơn
- **Lớp:** HN-K24-CNTT3
- **Dự án:** `ex08/app`

---

## 1. Tái hiện đúng hai bước trong lời kể (`docs/incident.md`)

Tái hiện trực tiếp với máy chủ chạy trên cơ sở dữ liệu `server/data.db` sạch (bằng chứng: [`evidence/02-repro-incident.txt`](evidence/02-repro-incident.txt) và [`evidence/03-find-overlaps-before-fix.txt`](evidence/03-find-overlaps-before-fix.txt)):

| Bước | Thao tác | Kết quả thực tế trước khi sửa | Kỳ vọng theo quy tắc nghiệp vụ |
|---|---|---|---|
| 1 | Anh Minh đặt **lịch lẻ**: Phòng Sen (`roomId: 1`), ngày `29/03/2027`, `09:00–10:00` | `HTTP 201 {"ok": true}` — đặt thành công (`id = 4`) | `201` (đặt thành công) |
| 2 | Chị Hà đặt **lịch lặp hằng tuần** 4 tuần từ `22/03/2027` (`22/03`, `29/03`, `05/04`, `12/04`), Phòng Sen, `09:00–10:00`, `skipConflicts: false` | `HTTP 201 {"ok": true, "createdCount": 4, "dates": ["2027-03-22", "2027-03-29", "2027-04-05", "2027-04-12"]}` — **web không hỏi gì**, chèn đè luôn ngày `29/03/2027` (`id = 6`) | `HTTP 409` với `partialConflict: true`, `conflictDates: ["2027-03-29"]` để web hiện hộp thoại hỏi trước khi đặt các tuần còn trống |
| 3 | Kiểm tra `GET /api/rooms?date=2027-03-29` | Phòng Sen trả về **2 khung giờ trùng nhau**: `09:00–10:00` và `09:00–10:00` | Chỉ được có 1 khung `09:00–10:00` |

Kết quả chạy `node scripts/find-overlaps.js` ngay sau bước tái hiện:

```text
┌─────────┬─────────┬──────────┬────────┬──────────────┬───────────────┬───────────────┐
│ (index) │ firstId │ secondId │ roomId │ date         │ firstSlot     │ secondSlot    │
├─────────┼─────────┼──────────┼────────┼──────────────┼───────────────┼───────────────┤
│ 0       │ 4       │ 6        │ 1      │ '2027-03-29' │ '09:00-10:00' │ '09:00-10:00' │
└─────────┴─────────┴──────────┴────────┴──────────────┴───────────────┴───────────────┘
1 overlapping pair(s)
```

---

## 2. Thử đổi thứ tự (lịch lặp trước, lịch lẻ sau) để thu hẹp chỗ nghi

Thử nghiệm trên phòng/ngày sạch khác (Phòng Trúc, `roomId: 2`, bằng chứng: [`evidence/04-reverse-order-check.txt`](evidence/04-reverse-order-check.txt)):

| Bước | Thao tác | Kết quả |
|---|---|---|
| 1 | Đặt **lịch lặp trước**: Phòng Trúc, từ `12/04/2027`, 4 tuần (`12/04`, `19/04`, `26/04`, `03/05`), `09:00–10:00` | `HTTP 201` — tạo đủ 4 buổi |
| 2 | Đặt **lịch lẻ sau** vào đúng tuần 2: Phòng Trúc, ngày `19/04/2027`, `09:00–10:00` | `HTTP 409 {"error": "Phòng đã có người đặt trong giờ này"}` — bị chặn đúng, không tạo cặp trùng mới |

**Kết luận thu hẹp chỗ nghi:**
- Nhánh đặt lịch lẻ (`!repeatWeekly`) kiểm tra trùng đúng với mọi buổi (kể cả buổi thuộc chuỗi lặp).
- Lỗi nằm gọn trong nhánh **kiểm tra trùng của lịch lặp hằng tuần (`repeatWeekly`)** khi chuỗi lặp gặp lịch có sẵn ở tuần khác tuần đầu tiên.

---

## 3. Nguyên nhân gốc và hai commit sửa lỗi

### Nguyên nhân gốc (`server/index.js` dòng 156)

Trong vòng lặp duyệt từng ngày `candidateDate` của chuỗi lặp:

```js
for (const candidateDate of candidateDates) {
  if (clashStmt.get(roomId, date, endTime, startTime)) { // LỖI: dùng `date` (ngày tuần 1) thay vì `candidateDate`
    conflictDates.push(candidateDate);
  } else {
    availableDates.push(candidateDate);
  }
}
```

- Vì mọi vòng lặp đều kiểm tra trùng trên ngày tuần đầu `date` (`2027-03-22`), khi tuần 1 trống nhưng tuần 2 (`2027-03-29`) đã có lịch anh Minh, `clashStmt` luôn trả rỗng → `conflictDates = []` → không trả `409 partialConflict` và chèn chồng lịch vào `2027-03-29`.
- Ngược lại, nếu chỉ tuần 1 bận còn các tuần sau trống, vòng lặp đánh dấu nhầm **cả chuỗi** là trùng và báo *"Tất cả các tuần được chọn đều đã có lịch đặt"* thay vì hỏi đặt các tuần còn trống.
- **Vì sao `npm test` ban đầu vẫn xanh (`27/27 pass`):** bài test `handles weekly recurring bookings and validation` trong `tests/booking.api.test.js` chỉ kiểm tra chuỗi 3 tuần trên ngày hoàn toàn trống, chưa có ca test nào cho trùng một phần (`partialConflict`).

### Quy trình 2 commit (test trượt trước, sửa sau)

| Commit | Nội dung | Tệp thay đổi | Kết quả `npm test` | Bằng chứng |
|---|---|---|---|---|
| `aef4278` | Điểm xuất phát | — | `27/27 pass, 0 fail` | `evidence/01-baseline-npm-test.txt` |
| `c11fda4` (**Commit 1**) | Thêm 2 test trượt tái hiện lỗi trùng tuần sau (`201 !== 409`) và lỗi trùng riêng tuần đầu (`partialConflict: undefined !== true`) | Chỉ `tests/booking.api.test.js` (`+87/-0`) | `27 pass, 2 fail` (đỏ đúng lý do) | `evidence/05-red-npm-test.txt` |
| `407a020` (**Commit 2**) | Đổi `date` → `candidateDate` ở `server/index.js` dòng 156; không sửa tệp test | Chỉ `server/index.js` (`+1/-1`) | `29/29 pass, 0 fail` | `evidence/06-green-npm-test.txt`, `evidence/07-fix-git-diff.txt` |

---

## 4. Chạy lại `find-overlaps.js` sau khi sửa & lời nhắn cho lễ tân

Kết quả chạy lại `node scripts/find-overlaps.js` trên cùng cơ sở dữ liệu sau khi áp dụng bản sửa ([`evidence/08-find-overlaps-after-fix.txt`](evidence/08-find-overlaps-after-fix.txt)):

```text
┌─────────┬─────────┬──────────┬────────┬──────────────┬───────────────┬───────────────┐
│ (index) │ firstId │ secondId │ roomId │ date         │ firstSlot     │ secondSlot    │
├─────────┼─────────┼──────────┼────────┼──────────────┼───────────────┼───────────────┤
│ 0       │ 4       │ 6        │ 1      │ '2027-03-29' │ '09:00-10:00' │ '09:00-10:00' │
└─────────┴─────────┴──────────┴────────┴──────────────┴───────────────┴───────────────┘
1 overlapping pair(s)
```

### Trao đổi gửi lễ tân

> **1. Bản sửa có làm mất cặp lịch trùng đã có không?**
> **Không.** Bản sửa chỉ chặn không cho phát sinh lịch trùng mới từ thời điểm này trở đi; toàn bộ lịch đã đặt trước đó (bao gồm cặp trùng **Phòng Sen ngày 29/03/2027, 09:00–10:00** giữa lịch `#4` của anh Minh và lịch `#6` của chị Hà) vẫn còn nguyên vì hệ thống không tự ý xóa lịch của người dùng.
>
> **2. Nên xử lý các cặp trùng đã có như thế nào?**
> - Dùng danh sách từ lệnh `node scripts/find-overlaps.js` để rà đủ các cặp lịch đang bị trùng (hiện có 1 cặp: `#4` và `#6`, Phòng Sen, `29/03/2027`, `09:00–10:00`).
> - Liên hệ trực tiếp anh Minh và chị Hà để thống nhất ai giữ Phòng Sen và ai chuyển sang phòng còn trống (Phòng Trúc hoặc Phòng Mai) hoặc đổi sang khung giờ khác.
> - Sau khi hai bên đồng ý, thao tác trên web: **hủy đúng buổi cần chuyển** (nếu hủy buổi của chị Hà thì chọn phạm vi *"Chỉ hủy buổi này"* để không mất các tuần khác của chuỗi lặp), rồi đặt lại vào phòng/giờ mới đã thống nhất. Sau cùng chạy lại `node scripts/find-overlaps.js` để xác nhận về `0 overlapping pair(s)`.

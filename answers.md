# Báo cáo xử lý sự cố: Hai nhóm cùng đến một phòng (Ex08)

## 1. Tái hiện trên web và thử đảo thứ tự

Đã khởi chạy ứng dụng (`npm run build` + `node server/index.js` tại `http://localhost:5191`) và thực hiện cả hai kịch bản trực tiếp trên giao diện `Đặt phòng`:

| Kịch bản | Phòng | Bước 1 | Bước 2 | Phản hồi của web ở Bước 2 | Kết quả kiểm tra màn `Phòng họp` ngày `29/03/2027` |
|---|---|---|---|---|---|
| **Kịch bản gốc** (lịch lẻ trước → lịch lặp sau, theo `docs/incident.md`) | Phòng Sen (`roomId = 1`) | Đặt lịch lẻ `"Lịch lẻ của anh Minh"`, ngày `29/03/2027`, `09:00–10:00` → `201 Created`, `"Đã đặt phòng"` | Đặt lịch lặp `"Lịch lặp của chị Hà"`, bắt đầu `22/03/2027`, `09:00–10:00`, lặp 4 tuần (22/03, 29/03, 05/04, 12/04) | `201 Created`, `"Đã đặt 4 buổi hằng tuần"`. **Không hiện hộp thoại hỏi trùng lịch** dù ngày `29/03/2027` đã có lịch. | Phòng Sen hiển thị **2 khung giờ trùng nhau**: `09:00–10:00 đã đặt` và `09:00–10:00 đã đặt`. |
| **Đảo thứ tự** (lịch lặp trước → lịch lẻ sau) | Phòng Trúc (`roomId = 2`) | Đặt lịch lặp `"Lịch lặp đặt trước"`, bắt đầu `22/03/2027`, `09:00–10:00`, lặp 4 tuần → `201 Created`, `"Đã đặt 4 buổi hằng tuần"` | Đặt lịch lẻ `"Lịch lẻ đặt sau"`, ngày `29/03/2027`, `09:00–10:00` | `409 Conflict`, `"Phòng đã có người đặt trong giờ này"`. Chặn đúng. | Phòng Trúc chỉ hiển thị **1 khung giờ**: `09:00–10:00 đã đặt`. |

### Chạy `node scripts/find-overlaps.js` sau tái hiện (trước khi sửa)

```text
┌─────────┬─────────┬──────────┬────────┬──────────────┬───────────────┬───────────────┐
│ (index) │ firstId │ secondId │ roomId │ date         │ firstSlot     │ secondSlot    │
├─────────┼─────────┼──────────┼────────┼──────────────┼───────────────┼───────────────┤
│ 0       │ 5       │ 7        │ 1      │ '2027-03-29' │ '09:00-10:00' │ '09:00-10:00' │
└─────────┴─────────┴──────────┴────────┴──────────────┴───────────────┴───────────────┘
1 overlapping pair(s)
```

### Thu hẹp chỗ nghi
- Đặt **lịch lặp trước, lịch lẻ sau** bị chặn đúng (`409 Conflict`) → nhánh kiểm tra trùng cho **lịch lẻ** (`!repeatWeekly`) hoạt động đúng.
- Đặt **lịch lẻ trước, lịch lặp sau** lại lọt qua mà không hỏi → lỗi nằm ở nhánh kiểm tra trùng khi tạo **lịch lặp hằng tuần** (`repeatWeekly === true`).

## 2. Nguyên nhân gốc và hai commit sửa lỗi

### Nguyên nhân gốc
Trong tệp `server/index.js` (dòng 154–162), vòng lặp kiểm tra từng ngày ứng viên của lịch lặp viết sai tham số ngày:

```js
for (const candidateDate of candidateDates) {
  if (clashStmt.get(roomId, date, endTime, startTime)) {
    conflictDates.push(candidateDate);
  } else {
    availableDates.push(candidateDate);
  }
}
```

Thay vì truyền `candidateDate` (ngày của từng tuần trong chuỗi lặp), mã lại truyền `date` (chỉ là ngày bắt đầu của tuần đầu tiên, ví dụ `2027-03-22`). Do đó:
- Nếu tuần đầu (`22/03/2027`) trống, `clashStmt.get` luôn trả về không trùng cho mọi tuần sau, khiến tuần 2 (`29/03/2027`) bị ghi đè trùng lịch mà web không hiện hộp thoại xác nhận `partialConflict`.
- Ngược lại, nếu chỉ tuần đầu bị trùng còn các tuần sau trống, hệ thống lại báo sai rằng toàn bộ các tuần đều đã có lịch đặt.

### Hai commit theo quy trình test trượt → sửa
1. **Commit 1 (`2223045`) — `test: add failing tests for recurring booking partial conflict detection`**:
   - Thêm 2 test vào `tests/booking.api.test.js`:
     - Lịch lẻ có sẵn ở tuần 2 (`2027-03-29`), đặt lịch lặp 4 tuần từ `2027-03-22` phải trả về `409` với `partialConflict: true`, `conflictDates: ['2027-03-29']`, `availableDates: ['2027-03-22', '2027-04-05', '2027-04-12']`; sau đó gửi lại với `skipConflicts: true` chỉ tạo 3 buổi trống và giữ nguyên lịch lẻ ngày `2027-03-29`.
     - Lịch lẻ có sẵn ở tuần 1 (`2031-03-03`), đặt lịch lặp 3 tuần phải trả về `partialConflict: true` thay vì báo trùng toàn bộ.
   - Chạy `npm test`: **27 pass, 2 fail** (đúng lỗi kỳ vọng: `201 !== 409` và `undefined !== true`).
2. **Commit 2 (`3869d56`) — `fix: check conflict against candidateDate in weekly recurring bookings`**:
   - Đổi `clashStmt.get(roomId, date, endTime, startTime)` thành `clashStmt.get(roomId, candidateDate, endTime, startTime)` trong `server/index.js`.
   - Chạy `npm test`: **29/29 pass, 0 fail**.

## 3. Rà dữ liệu sau khi sửa & Ghi chú gửi lễ tân

### Kết quả chạy lại `node scripts/find-overlaps.js` sau khi sửa

```text
┌─────────┬─────────┬──────────┬────────┬──────────────┬───────────────┬───────────────┐
│ (index) │ firstId │ secondId │ roomId │ date         │ firstSlot     │ secondSlot    │
├─────────┼─────────┼──────────┼────────┼──────────────┼───────────────┼───────────────┤
│ 0       │ 5       │ 7        │ 1      │ '2027-03-29' │ '09:00-10:00' │ '09:00-10:00' │
└─────────┴─────────┴──────────┴────────┴──────────────┴───────────────┴───────────────┘
1 overlapping pair(s)
```

### Ghi chú gửi lễ tân
- **Bản sửa có làm mất cặp trùng đã có không?**
  **Không.** Bản sửa chỉ ngăn phát sinh lịch trùng mới kể từ sau khi cập nhật mã; hệ thống **không tự động xóa hay sửa bất kỳ lịch nào người dùng đã đặt** (đúng quy tắc nghiệp vụ). Vì vậy, cặp lịch trùng ngày `29/03/2027` lúc `09:00–10:00` ở **Phòng Sen** (`firstId = 5` của anh Minh và `secondId = 7` của chị Hà) vẫn còn nguyên trong dữ liệu.
- **Lễ tân nên xử lý thế nào?**
  1. Dựa vào danh sách từ `node scripts/find-overlaps.js`, xác định đúng hai nhóm bị trùng ở **Phòng Sen** ngày **29/03/2027** khung **09:00–10:00** (anh Minh và chị Hà).
  2. Liên hệ trực tiếp hai nhóm để thống nhất phương án phù hợp nhất:
     - **Phương án 1 (đổi phòng):** Chuyển một nhóm sang phòng còn trống cùng khung giờ `09:00–10:00` ngày `29/03/2027` (hiện **Phòng Mai** sức chứa 20 người đang trống cả ngày `29/03/2027`).
     - **Phương án 2 (đổi giờ):** Một nhóm dùng chức năng đổi giờ sang khung giờ khác trong ngày `29/03/2027` ở Phòng Sen.
     - **Phương án 3 (hủy riêng buổi trùng):** Nếu một nhóm hủy buổi ngày `29/03/2027`, lưu ý chọn **chỉ hủy buổi này** (không chọn hủy các buổi tiếp theo) để giữ nguyên các tuần còn lại trong chuỗi lặp của chị Hà.
  3. Sau khi hai nhóm xác nhận và cập nhật xong trên web, chạy lại `node scripts/find-overlaps.js` để chắc chắn kết quả về `0 overlapping pair(s)`.

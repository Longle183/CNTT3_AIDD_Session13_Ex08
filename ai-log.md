# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `[Nâng cao] Hai nhóm cùng đến một phòng` — đọc `docs/incident.md`, tái hiện đúng hai bước trên web và chạy `node scripts/find-overlaps.js`, thử đổi thứ tự (đặt lịch lặp trước, lịch lẻ sau), làm theo quy trình test trượt -> nguyên nhân -> sửa trong hai commit, chạy lại `find-overlaps.js`, viết ghi chú cho lễ tân, hoàn thiện `answers.md`, `ai-log.md`, `evidence/` và đẩy lên repo GitHub `CNTT3_AIDD_Session13_Ex08`. | Agent đã: (1) kiểm tra baseline `npm test` (27/27 pass); (2) khởi chạy web và tái hiện cả kịch bản gốc trên Phòng Sen (tạo trùng ngày 29/03/2027, `find-overlaps.js` báo 1 cặp trùng `firstId=5, secondId=7`) lẫn kịch bản đảo thứ tự trên Phòng Trúc (bị chặn 409); (3) xác định nguyên nhân gốc tại `server/index.js` dòng 158 dùng `date` thay vì `candidateDate`; (4) thêm 2 test vào `tests/booking.api.test.js`, xác nhận trượt (`27 pass, 2 fail`) và commit (`2223045`); (5) sửa 1 dòng trong `server/index.js`, xác nhận `npm test` xanh (`29/29 pass`) và commit (`3869d56`); (6) chạy lại `find-overlaps.js` (vẫn còn 1 cặp trùng cũ) và viết ghi chú cho lễ tân cùng bộ `answers.md`, `ai-log.md`, `evidence/`. | Đã kiểm tra trực tiếp: (1) kết quả tái hiện trên web qua trình duyệt và output `node scripts/find-overlaps.js` trước và sau khi sửa; (2) output `npm test` ở trạng thái RED (2 fail đúng lỗi kỳ vọng) và GREEN (29/29 pass); (3) `git log` có đủ hai commit riêng cho test trượt và bản sửa cùng `git diff` chỉ sửa đúng 1 biến `date` -> `candidateDate`; (4) đối chiếu đủ mục yêu cầu nộp bài (`answers.md`, `ai-log.md`, `evidence/`, không đưa `node_modules` hay `server/data.db` lên GitHub). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch so với yêu cầu nghiệp vụ và quy trình.
- Phát hiện bằng cách nào: Đã kiểm tra lần lượt từng bước: chạy `npm test` trước khi thêm test (27/27 pass), sau khi thêm test trước khi sửa (27 pass / 2 fail đúng hai case trùng lịch lặp ở tuần sau và tuần đầu), sau khi sửa (29/29 pass), kiểm tra `node scripts/find-overlaps.js` trước và sau khi sửa (vẫn giữ nguyên 1 cặp trùng cũ `firstId = 5, secondId = 7`, không tự xóa dữ liệu người dùng), kiểm tra `git status` và `git log` xác nhận đúng thứ tự commit và `.gitignore` loại trừ `node_modules/`, `dist/`, `server/data.db`.
- Đã xử lý và kiểm lại ra sao: Không cần sửa lại; toàn bộ bằng chứng chạy lệnh đã được lưu vào thư mục `evidence/`.

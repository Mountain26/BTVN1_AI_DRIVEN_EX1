# Review bài làm C3: Bảng trường hợp cho bộ lọc sắp đến hạn

## 1. Danh sách file đã chỉnh sửa / tạo mới và vị trí

| Thao tác | Tên file | Đường dẫn đầy đủ | Mục đích |
|---|---|---|---|
| Chỉnh sửa | `script.js` | `C:\Users\OS\Downloads\C3\C3\starter\script.js` | Giữ nguyên mã nền, hoàn thành mảng `cases` với 4 hàng kiểm thử |
| Tạo mới | `tra_loi.md` | `C:\Users\OS\Downloads\C3\C3\tra_loi.md` | Giải thích lý do chọn từng hàng trong `cases` (1 câu mỗi hàng) |
| Tạo mới | `review.md` | `C:\Users\OS\Downloads\C3\C3\review.md` | File tổng hợp review bài làm và danh sách file đã tạo/chỉnh sửa |

## 2. Review nội dung bài làm đối chiếu với `de_bai.md`

### a. Bảng `cases` trong `starter/script.js`
- **Giữ nguyên mã nền:** Không chỉnh sửa `tasks`, `todayLocal`, `overdue`.
- **Số lượng & định dạng:** Gồm 4 hàng (đạt yêu cầu tối thiểu 4 hàng), tên các hàng không trùng nhau, đúng cấu trúc `[tên hàng, new Date(...), 'mã_việc']`:
  1. `['A 09:00 07/12', new Date(2026, 11, 7, 9, 0), 'T2,T4,T6']`
  2. `['B 05:00 07/12', new Date(2026, 11, 7, 5, 0), 'T2,T4,T6']`
  3. `['C 10:00 31/12', new Date(2026, 11, 31, 10, 0), 'T7']`
  4. `['D 10:00 09/12', new Date(2026, 11, 9, 10, 0), '']`
- **Độ phủ các tình huống sai phổ biến:**
  - Bắt được bản quên kiểm tra `!t.done` (`T5` hạn `2026-12-07` đã xong không xuất hiện).
  - Bắt được bản lấy ngày theo giờ UTC ở mốc sáng sớm trước `07:00` (`B 05:00 07/12`).
  - Bắt được bản tính ngày mai bằng cách cộng trực tiếp `getDate() + 1` qua ranh giới cuối tháng/cuối năm (`C 10:00 31/12`).
  - Bắt được bản chỉ lọc việc hôm nay hoặc chỉ lọc việc ngày mai (`A` và `B` gồm cả `T2` hôm nay và `T4, T6` ngày mai).
  - Kiểm tra trường hợp không có việc nào thỏa điều kiện trả về `''` và loại bỏ việc quá hạn, xa hạn, hoặc `due: null` (`D 10:00 09/12`).

### b. Giải thích trong `tra_loi.md`
- Đáp ứng đúng quy cách mỗi hàng 1 câu giải thích rõ lý do chọn thời điểm và lỗi sai mà hàng đó phát hiện được.

## 3. Kết quả tự kiểm tra (`node kiem_tra.js`)
Chạy lệnh `node kiem_tra.js` trong thư mục `C:\Users\OS\Downloads\C3\C3`:
- **Kết quả:** `11/11 mục đạt` (exit code `0`).
- Toàn bộ 11 mục kiểm tra về mã nền, định dạng bảng, tính đúng đắn theo định nghĩa và khả năng bắt 5 bản cài đặt sai điển hình đều đạt.

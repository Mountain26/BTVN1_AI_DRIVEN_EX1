# Trả lời bài C3: Bảng trường hợp cho bộ lọc sắp đến hạn

- **A 09:00 07/12** (`'T2,T4,T6'`): Hàng mẫu ban ngày kiểm tra việc lấy đủ cả việc hôm nay (`T2`) lẫn ngày mai (`T4`, `T6`) và loại bỏ việc đã hoàn thành (`T5`).
- **B 05:00 07/12** (`'T2,T4,T6'`): Thời điểm sáng sớm trước 07:00 giờ Việt Nam dùng để bắt lỗi bản cài đặt lấy ngày theo giờ UTC (bị lùi về 22:00 ngày 06/12 nên trả về sai `T1,T2`).
- **C 10:00 31/12** (`'T7'`): Thời điểm cuối tháng, cuối năm dùng để bắt lỗi bản tính ngày mai bằng cách cộng trực tiếp 1 vào số ngày (`2026-12-32` thay vì `2027-01-01`, làm sót `T7`).
- **D 10:00 09/12** (`''`): Thời điểm không có việc nào sắp đến hạn dùng để kiểm tra đầu ra rỗng `''` và xác nhận các việc quá hạn, xa hạn hay không có hạn (`T8`) đều bị loại.

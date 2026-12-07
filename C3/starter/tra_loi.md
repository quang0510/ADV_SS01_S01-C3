# C3. Lý do chọn từng hàng trong bảng trường hợp

- **A 09:00 07/12** (`'T2,T4,T6'`): Chọn thời điểm ban ngày có cả việc hạn hôm nay (T2), hạn ngày mai (T4, T6) và việc đã xong cùng ngày (T5) để kiểm tra đúng định nghĩa cơ bản, đồng thời bắt các bản sai chỉ lấy hôm nay, chỉ lấy ngày mai hoặc quên lọc việc đã xong.
- **B 01:00 07/12** (`'T2,T4,T6'`): Chọn thời điểm sáng sớm trước 07:00 để bắt bản sai lấy ngày theo giờ UTC (chậm 7 tiếng so với giờ Việt Nam, sẽ bị lùi về 06/12 và trả nhầm `'T1,T2'`).
- **C 09:00 31/12** (`'T7'`): Chọn ngày cuối tháng kiêm cuối năm để bắt bản sai tính ngày mai bằng cách cộng 1 trực tiếp vào số ngày (`2026-12-32`) thay vì chuyển sang `2027-01-01` nên bỏ sót T7.
- **D 09:00 15/12** (`''`): Chọn ngày không có việc nào đến hạn trong hai ngày liên tiếp để kiểm tra trường hợp rỗng và bắt các bản sai lấy nhầm việc quá hạn, việc ở tương lai xa (T7) hoặc việc không có hạn (`due: null` như T8).
- **E 23:30 06/12** (`'T1,T2'`): Chọn thời điểm sát nửa đêm mà cả hôm nay lẫn ngày mai đều có việc đã xong (T3, T5) lẫn việc chưa xong (T1, T2) để bắt lỗi lệch mốc ranh giới cuối ngày hoặc quên lọc trạng thái `done`.

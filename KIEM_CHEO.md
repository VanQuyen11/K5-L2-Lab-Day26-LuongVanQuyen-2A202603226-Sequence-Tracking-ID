# Biên bản kiểm chéo

Tên trong cột đầu thể hiện người được phân công phụ trách kiểm chéo. Trạng thái mô tả bản dữ liệu hiện tại, không xác nhận người đó đã trực tiếp thực hiện từng thao tác. Đánh giá phạm vi 40 m dựa trên ước lượng, chưa có pose/hiệu chuẩn chuẩn để kết luận chính xác.

| Người phụ trách theo phân công | Khúc được kiểm | Frame | Vật / `gid` | Vấn đề phát hiện | Trạng thái sửa |
|---|---|---|---|---|---|
| Quyến | Hoàng (4–9) | f5–9 | `Van` (`gid 12`) & `Car` trùng | Xe minibus bị gán đúp `Car` và `Truck`, kích thước nhảy giữa các frame | Đã sửa: xóa khối thừa, chốt `Van` `4,96 × 2,11 × 2,00 m` |
| Quyến | Hoàng (4–9) | f5–8 | Người đi bộ vỉa hè phải (`gid 1–5`) | Nhảy Track chéo làn ở `f7–8`, hướng lệch hơn 15° qua mốc bàn giao `f4→f5` | Đã sửa: tách đúng từng người, chuẩn hóa hướng ~`0°` |
| Quyến | Hoàng (4–9) | f5–9 | `gid 3` & `gid 8` | `gid 3` bị cắt sớm sau `f4` dù vẫn thấy trên ảnh `f5–7`; `gid 8` còn cờ `uncertain` ở `f5–9` | Đã sửa: nối `gid 3` qua `f5–7`, xác nhận `gid 8` (`Occluded` tại `f9`) |
| Quyến | Hoàng (4–9) | f6, f9 | `gid 11` (cũ `gid 12`) | Đoạn `f5–9` chỉ có 5–9 điểm LiDAR | Đã sửa: cắt đoạn đầu thưa điểm, giữ từ `f10` (16–47 điểm) |
| Hoàng | Linh (9–15) | f10–13 | `Cyclist` (`gid 10`) | Thiếu nhãn `Cyclist` hoặc bị nhận nhầm thành `Pedestrian` | Đã sửa: chốt lớp `Cyclist` `1,80 × 0,70 × 1,70 m` tới `f13` |
| Hoàng | Linh (9–15) | f10–15 | `gid 14` (SLK) & người vỉa hè | Có khối `Car` phụ trùng và vài hộp dưới 10 điểm hoặc lệch cao độ | Đã sửa: giữ `gid 14` liên tục, hạ đáy khớp mặt đất LiDAR |
| Hoàng | Linh (9–15) | f10–15 | Xe buýt lớn giữa đường | Mang nhãn `Truck` dù là xe buýt ngoài 5 lớp guideline | Đã sửa: loại khỏi bộ nhãn theo thống nhất nhóm |
| Linh | Tuấn (15–24) | f17–21 | `gid 14` (Mercedes SLK) | Bị tách thành 2 Track (`f8–16` và `f22–24`) khi `Van` đi ngang che khuất | Đã sửa: gộp thành 1 `gid 14`, bật `Occluded` tại `f17–20`, mở lại ở `f21` |
| Linh | Tuấn (15–24) | f19–22 | `gid 21` (cũ `gid 22`) & khối sau lưng xe | `f19–20` có 5–9 điểm; còn khối giả sau tường nhà bên phải ở `f24` | Đã sửa: xóa khối sau xe/tường, cắt `f19–20` giữ `f21–23` |
| Linh | Tuấn (15–24) | f16–24 | Đáy hộp & `uncertain` | Một số hộp còn `uncertain=có` và cao độ `z` lệch mặt đường dốc | Đã sửa: căn lại đáy hộp theo mặt đất LiDAR, bỏ `uncertain` |
| Tuấn | Quyến (0–4) | f0–4 | Hộp sau lưng xe & `Van` (`f0`) | Bản đầu còn khối sau xe (`-137°..-162°`) và `Van` tại `f0` ở khoảng cách ~40,7 m | Đã sửa: xóa khối sau xe, cắt `Van` tại `f0` giữ `f1–22` |
| Tuấn | Quyến (0–4) | f1–4 | `gid 3` & `gid 11` (cũ `gid 12`) | `gid 3` ở `f1` trùng tâm `gid 1` và quay ngược `180°`; `gid 11` ở `f1–4` dưới 10 điểm | Đã sửa: tách tâm + xoay `gid 3` về `0°`, cắt đoạn đầu thưa điểm |
| Tuấn | Quyến (0–4) | f0–4 | Toàn job & `SO_ID.csv` | Đồng bộ `gid 1..27` liên tiếp sau khi bỏ xe buýt và kiểm tra ghép `f4→f5` | Đã sửa: `0` khác biệt trên `khac_biet_p1.csv` và `khac_biet_p2.csv` |

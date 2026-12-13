# Sổ quyết định

Bảng ghi các quyết định áp dụng cho dữ liệu và vai trò phụ trách theo phân công; không thay cho biên bản họp hay lịch sử thao tác của từng người. Các mốc khoảng cách 40 m là ước lượng vì thiếu pose/hiệu chuẩn chuẩn. Việc loại xe buýt được người dùng xác nhận trực tiếp.

| Frame / Vấn đề | Tình huống | Quyết định của nhóm | Người phụ trách theo phân công |
|---|---|---|---|
| Frame 0 & 12: xe đạp dựng bên vỉa hè phải | Cạnh gốc cây vỉa hè phải có 1 xe đạp dựng không có người ngồi hay dắt | Không gán `Cyclist` theo đúng guideline (chỉ gán người đang ngồi trên xe đạp) | Phạm Việt Hoàng |
| Frame 0–13: nữ đi xe đạp ngược chiều | Phụ nữ đang đạp xe bên trái đường hướng về xe ghi hình | Gán thống nhất 1 khối lớp `Cyclist` (`gid 10`, kích thước `1,80 × 0,70 × 1,70 m`) bao gồm cả người và xe | Phạm Việt Hoàng |
| Frame 1–22: xe minibus xanh rêu | Bản đầu bị gán đúp cả `Car` và `Truck` trên cùng thân xe | Xóa khối thừa, chốt 1 Track lớp `Van` (`gid 12`, kích thước `4,96 × 2,11 × 2,00 m`) | Phạm Việt Hoàng |
| Toàn chuỗi: xe buýt lớn giữa đường | Xe buýt dài hơn 12 m nằm ngoài 5 lớp của guideline (`Van` chỉ gồm minibus cỡ nhỏ) | Loại khỏi bộ nhãn nộp thay vì ép sang `Van` hoặc `Truck` | Cả nhóm (Hoàng ghi sổ) |
| Toàn chuỗi: phạm vi nhìn thấy & 40 m | Bản gốc còn nhiều khối phía sau xe ghi hình, sau tường nhà hoặc quá 40 m (gồm `Van` tại `f0`) | Rà các khối ngoài góc nhìn và khoảng cách ước lượng; chưa xác nhận chính xác toàn bộ ngưỡng 40 m; do backup không kèm ma trận hiệu chuẩn/pose chuẩn nên nhóm đối chiếu đồng thời ảnh camera, vòng quét LiDAR và 3 hình chiếu | Lương Văn Quyến |
| Ngưỡng ≥ 10 điểm LiDAR | Các frame đầu thưa điểm (`gid 11` cũ tại `f1–9`, `gid 21` cũ tại `f19–20`) chỉ có 5–9 điểm | Cắt đoạn đầu chưa đủ 10 điểm thay vì nới hộp; các frame giữa bị che khuất thật thì giữ Track và bật `Occluded` | Phạm Anh Tuấn |
| Frame 17–21: Mercedes SLK (`gid 14`) | Xe đỗ bên trái bị xe `Van` đi ngang che hoàn toàn tại `f17–20` (0 điểm) rồi hiện lại ở `f21` (58 điểm) | Giữ nguyên 1 Track `gid 14` xuyên suốt `f8–24`, bật `Occluded` tại `f17–20` và tắt `Occluded` tại `f21` | Nguyễn Thảo Linh |
| Frame 4–9: người đi bộ (`gid 3`, `gid 8`) | `gid 8` có 4 điểm ở `f4` và 3 điểm ở `f9`; `gid 3` đi tiếp sau `f4` trên ảnh `000005–000007.jpg` | Giữ `gid 8` (`f0–18`) với `Occluded` ở `f4, f9`; nối `gid 3` qua `f5–7` (55/201/207 điểm) và đặt `Outside` ở `f8` | Phạm Anh Tuấn |
| Chuẩn hóa `gid` Phase 2 | Sau khi loại xe buýt, dãy `gid` bị khuyết số 10 | Đánh số lại liên tiếp `1..27` (`11..28` cũ thành `10..27`), khóa kích thước theo Track và đồng bộ `SO_ID.csv` | Nguyễn Thảo Linh |

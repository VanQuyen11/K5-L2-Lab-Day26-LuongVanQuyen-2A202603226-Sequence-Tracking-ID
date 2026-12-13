# Báo cáo nhóm — Day 26

Nhóm gồm Lương Văn Quyến, Phạm Việt Hoàng, Nguyễn Thảo Linh và Phạm Anh Tuấn. Dữ liệu gồm 25 frame LiDAR kèm ảnh camera. Mục tiêu là gán cuboid đúng lớp, giữ kích thước ổn định và theo dõi cùng một vật bằng một gid.

## Phân công

| Thành viên | STT / khúc xuất | Vai trò | Phần kiểm chéo |
|---|---|---|---|
| Lương Văn Quyến — 2A202603226 | 1 / 0–4 | Trưởng nhóm, ghép và bàn giao | Hoàng, 4–9 |
| Phạm Việt Hoàng — 2A202603254 | 2 / 4–9 | Guideline, lớp và hình học | Linh, 9–15 |
| Nguyễn Thảo Linh — 2A202603253 | 3 / 9–15 | Sổ gid, nối Track | Tuấn, 15–24 |
| Phạm Anh Tuấn — 2A202603232 | 4 / 15–24 | QC và báo cáo | Quyến, 0–4 |

Các job CVAT không gối frame: 0–4, 5–9, 10–15, 16–24. Khi xuất tệp cá nhân, frame 4, 9 và 15 được thêm làm phần gối theo quy định.

## Nguồn dữ liệu và phạm vi xác nhận

Theo xác nhận của người dùng, bản gốc của các thành viên được gán độc lập. Đây là xác nhận do người dùng cung cấp; chưa có lịch sử thao tác cá nhân để kiểm chứng riêng. Trong quá trình xử lý repo đã có bước chạy mô hình tạo ứng viên và các lần chỉnh sửa annotation bằng script/API. Vì vậy, báo cáo phân biệt bản gốc được xác nhận với bản cuối sau xử lý, không mô tả mọi thao tác ở bản cuối là thành viên tự gán tay.

Phân công trong bảng thể hiện trách nhiệm của từng người. Không dùng phân công để suy ra ai đã trực tiếp chạy từng lệnh, phát hiện từng lỗi hoặc tham gia một buổi hiệu chỉnh chưa có biên bản thời điểm đó.

## Kết quả hiện tại

| Tệp cá nhân | Frame xuất | Hộp Phase 1/2 | Track Phase 2 |
|---|---|---:|---:|
| 1.json | 0–4 | 54 | 11 |
| 2.json | 4–9 | 62 | 13 |
| 3.json | 9–15 | 64 | 14 |
| 4.json | 15–24 | 84 | 19 |

Sau ghép, toàn chuỗi có **234 hộp và 27 gid liên tiếp**. Số hộp theo lớp: 140 Pedestrian, 58 Car, 22 Van và 14 Cyclist. Các tệp cá nhân có frame gối và có thể chứa cùng một đối tượng, nên tổng số dòng của chúng không phải số hộp hoặc số vật duy nhất.

Cả Phase 1 và Phase 2 đều đạt 0 lỗi cấu trúc bằng tools/kiem_tra.py. Đối chiếu Phase 2 với CVAT không có khác biệt về hình học, lớp, cờ Occluded và thuộc tính. Phép đếm đúng biên cuboid không phát hiện hộp non-occluded dưới 10 điểm; không thấy đổi lớp/kích thước theo gid hoặc bước nhảy yaw trên 15°. Các cảnh báo ZIP liên quan tệp cục bộ được Git bỏ qua.

Không trình bày số hộp 639 hoặc số Track 142 của bản thử nghiệm đầu như số dòng bất đồng: đây là các đại lượng khác nhau. Kết quả ghép không có dòng khác biệt cũng không tự chứng minh việc kiểm chéo độc lập, do các frame gối trong bản xuất lấy từ cùng dữ liệu đã tổng hợp.

## Các trường hợp cần chú ý

Xe buýt lớn đã được loại khỏi annotation theo xác nhận vì không thuộc danh mục năm lớp; minibus xanh rêu giữ lớp Van, người đang đạp xe giữ lớp Cyclist. Xe đạp dựng không người không thuộc Cyclist.

Mercedes gid 14 có đoạn bị Van che ở f17–20 rồi xuất hiện lại. Track được giữ liên tục với Occluded ở đoạn che khuất. Nhóm người đi bộ bên phải cần phân biệt từng người qua các frame, tránh ghép theo khoảng cách gần nhất khi họ đứng sát nhau.

Backup không kèm pose và hiệu chuẩn camera chuẩn. Khoảng cách 40 m hiện dựa vào đối chiếu gián tiếp, chưa thể khẳng định chính xác mốc 40,7 m hoặc mọi hộp đều trong giới hạn. Kiểm tra số điểm và góc không thay thế việc đánh giá đúng vật, đúng đầu xe và độ khít.

## Hồ sơ và lịch sử nộp

Các tệp Phase 1/2 và goc/ hiện đã có trong nop_bai; sổ gid, quyết định và biên bản nằm ở thư mục gốc. Chưa tìm thấy commit Phase 1 trong lịch sử được kiểm tra. Commit mới không thay thế bằng chứng đã nộp đúng mốc trước đây. Từng thành viên cần xác nhận báo cáo và tự nộp link bằng tài khoản LMS theo quy định.

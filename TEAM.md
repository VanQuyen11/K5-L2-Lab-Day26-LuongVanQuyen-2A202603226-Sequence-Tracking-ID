# Team

## Thông tin nhóm

- Tên nhóm: Nhóm Lương Văn Quyến
- Lớp / Level: K5 - L2
- Repo nhóm: `K5-L2-Lab-Day26-LuongVanQuyen-2A202603226-Sequence-Tracking-ID`

## Thành viên

Số thứ tự (`STT`) trong bảng này khớp với tên tệp cá nhân `1.json`, `2.json`, `3.json`, `4.json` và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Lương Văn Quyến | 2A202603226 | 26ai.quyenlv@vinuni.edu.vn | 0–4 | Trưởng nhóm |
|   2 | Phạm Việt Hoàng | 2A202603254 | 26ai.hoangpv2@vinuni.edu.vn | 4–9 | Giữ guideline |
|   3 | Nguyễn Thảo Linh | 2A202603253 | 26ai.linhnt5@vinuni.edu.vn | 9–15 | Giữ sổ ID |
|   4 | Phạm Anh Tuấn | 2A202603232 | 26ai.tuanpa@vinuni.edu.vn | 15–24 | QC (kiêm viết báo cáo & kiểm hướng/kích thước) |

*(Phân công kiểm chéo theo vòng: Quyến kiểm khúc Hoàng `4–9`; Hoàng kiểm khúc Linh `9–15`; Linh kiểm khúc Tuấn `15–24`; Tuấn kiểm khúc Quyến `0–4`. Trên CVAT chia 4 job không lặp frame `0–4`, `5–9`, `10–15`, `16–24`; khi xuất ra `nop_bai/` xuất đủ 1 frame gối theo bảng trên.)*

Các mục dưới đây là phân công trách nhiệm. Người dùng xác nhận bản gốc được gán độc lập; bản cuối đã trải qua các bước xử lý và chỉnh sửa được mô tả trong [báo cáo nhóm](report/team/group_report.md). Phân công không thay thế lịch sử thao tác hay xác nhận hoàn thành của từng thành viên.

## Cá nhân

### Lương Văn Quyến - 2A202603226

- **STT & khúc phụ trách:** STT 1, khúc frame `0–4` (kiểm chéo khúc `4–9` của Hoàng).
- **Vai trò & phần việc cụ thể:** Trưởng nhóm, quản lý `TEAM.md`, chạy `tools/ghep.py` và `tools/kiem_tra.py`, bàn giao `gid` đầu chuỗi tại frame 4.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p2/1.json`, [report/team/2A202603226_LuongVanQuyen.md](report/team/2A202603226_LuongVanQuyen.md).

### Phạm Việt Hoàng - 2A202603254

- **STT & khúc phụ trách:** STT 2, khúc frame `4–9` (kiểm chéo khúc `9–15` của Linh).
- **Vai trò & phần việc cụ thể:** Giữ guideline, cập nhật `QUYET_DINH.md`, kiểm tra lớp `Car`/`Van`/`Cyclist`, kích thước thân xe và cao độ đáy hộp.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`, `nop_bai/p1/2.json`, `nop_bai/p2/2.json`, `QUYET_DINH.md`, [report/team/2A202603254_PhamVietHoang.md](report/team/2A202603254_PhamVietHoang.md).

### Nguyễn Thảo Linh - 2A202603253

- **STT & khúc phụ trách:** STT 3, khúc frame `9–15` (kiểm chéo khúc `15–24` của Tuấn).
- **Vai trò & phần việc cụ thể:** Giữ sổ ID `SO_ID.csv`, theo dõi cấp `gid 1..27` liên tiếp và kiểm tra nối Track tại ranh giới frame 9 và frame 15.
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`, `nop_bai/p1/3.json`, `nop_bai/p2/3.json`, `SO_ID.csv`, [report/team/2A202603253_NguyenThaoLinh.md](report/team/2A202603253_NguyenThaoLinh.md).

### Phạm Anh Tuấn - 2A202603232

- **STT & khúc phụ trách:** STT 4, khúc frame `15–24` (kiểm chéo khúc `0–4` của Quyến).
- **Vai trò & phần việc cụ thể:** QC toàn chuỗi, ghi biên bản `KIEM_CHEO.md`, kiểm tra hướng đầu xe/mặt người, xử lý đoạn bị che `Occluded`/`Outside` và tổng hợp `report/team/group_report.md`.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p1/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md`, [report/team/2A202603232_PhamAnhTuan.md](report/team/2A202603232_PhamAnhTuan.md).

# Báo cáo cá nhân — Nguyễn Thảo Linh

MSSV: **2A202603253**. STT trong nhóm: **3**, tương ứng tệp `3.json`. Vai trò: Giữ sổ ID và kiểm tra nối Track. Tài khoản CVAT: `lbx_annotator3`.

## Phần việc được phân công

Em phụ trách khúc **9–15**, Job 108, và kiểm chéo phần của Tuấn, khúc 15–24. Phần việc được phân cho em là đối chiếu SO_ID.csv với các Track, theo dõi vật qua frame 9 và 15, kiểm tra các đoạn mất dấu rồi xuất hiện lại. Khi hai người đi gần nhau, việc nối Track cần xét cả diễn tiến vị trí thay vì chỉ chọn hộp gần nhất.

## Kết quả của phần phụ trách

Dãy gid hiện tại liên tục từ 1 đến 27. Khúc xuất 9–15 có 14 Track và 64 hộp, gồm frame gối 9. Trường hợp xe Mercedes gid 14 bị Van che là ví dụ cần giữ một danh tính xuyên suốt nhưng phân biệt rõ Occluded với Outside.

| Nội dung | Kết quả trong tệp hiện tại |
|---|---:|
| Cuboid Phase 1 | 64 |
| Track Phase 2 | 14 |
| Hộp hoạt động Phase 2 trong khúc xuất | 64 |

Bộ toàn chuỗi có 234 hộp và 27 gid. Hai lệnh kiểm tra cấu trúc Phase 1/2 đều báo 0 lỗi. Frame gối được tính trong từng tệp cá nhân, vì vậy không cộng thẳng số hộp hoặc Track của bốn người để suy ra tổng toàn chuỗi.

## Nhận xét

Điểm cần lưu ý trong vai trò này là kiểm tra nguyên nhân của lỗi, không chỉ làm cho số liệu vượt ngưỡng. Backup thiếu pose và hiệu chuẩn camera chuẩn, nên phạm vi 40 m chưa được xác minh chính xác bằng phép chiếu. Các kết luận về phần việc của thành viên cần được thành viên xác nhận trước khi nộp.

## Bằng chứng

Tệp của phần phụ trách: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`; bản lưu trong `nop_bai/p1/goc/3.json` và `nop_bai/p2/goc/3.json`. Phân công và kết quả chung ở [TEAM.md](../../TEAM.md), [KIEM_CHEO.md](../../KIEM_CHEO.md) và [báo cáo nhóm](group_report.md). Phạm vi xác nhận nguồn bản gốc và quá trình chỉnh sửa được ghi trong báo cáo nhóm.

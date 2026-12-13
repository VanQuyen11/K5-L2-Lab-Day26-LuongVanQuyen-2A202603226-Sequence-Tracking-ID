# Báo cáo cá nhân — Lương Văn Quyến

MSSV: **2A202603226**. STT trong nhóm: **1**, tương ứng tệp `1.json`. Vai trò: Trưởng nhóm, ghép dữ liệu và bàn giao. Tài khoản CVAT: `lbx_annotator1`.

## Phần việc được phân công

Em phụ trách khúc **0–4**, Job 106, và kiểm chéo phần của Hoàng, khúc 4–9. Phần việc được phân cho em là quản lý TEAM.md, theo dõi các gid đầu chuỗi và đối chiếu frame 4 với khúc tiếp theo. Những điểm cần chú ý ở phần này là nhóm người đi bộ bên phải, xe đỗ bên trái và thời điểm Van đi vào vùng gán.

## Kết quả của phần phụ trách

Kết quả của khúc 0–4 hiện có 54 hộp trong cả hai phase. Việc kiểm tra bàn giao cần dựa vào vị trí và danh tính từng vật; file ghép không có khác biệt chỉ xác nhận dữ liệu xuất nhất quán.

| Nội dung | Kết quả trong tệp hiện tại |
|---|---:|
| Cuboid Phase 1 | 54 |
| Track Phase 2 | 11 |
| Hộp hoạt động Phase 2 trong khúc xuất | 54 |

Bộ toàn chuỗi có 234 hộp và 27 gid. Hai lệnh kiểm tra cấu trúc Phase 1/2 đều báo 0 lỗi. Frame gối được tính trong từng tệp cá nhân, vì vậy không cộng thẳng số hộp hoặc Track của bốn người để suy ra tổng toàn chuỗi.

## Nhận xét

Điểm cần lưu ý trong vai trò này là kiểm tra nguyên nhân của lỗi, không chỉ làm cho số liệu vượt ngưỡng. Backup thiếu pose và hiệu chuẩn camera chuẩn, nên phạm vi 40 m chưa được xác minh chính xác bằng phép chiếu. Các kết luận về phần việc của thành viên cần được thành viên xác nhận trước khi nộp.

## Bằng chứng

Tệp của phần phụ trách: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`; bản lưu trong `nop_bai/p1/goc/1.json` và `nop_bai/p2/goc/1.json`. Phân công và kết quả chung ở [TEAM.md](../../TEAM.md), [KIEM_CHEO.md](../../KIEM_CHEO.md) và [báo cáo nhóm](group_report.md). Phạm vi xác nhận nguồn bản gốc và quá trình chỉnh sửa được ghi trong báo cáo nhóm.

# Báo cáo cá nhân — Phạm Anh Tuấn

MSSV: **2A202603232**. STT trong nhóm: **4**, tương ứng tệp `4.json`. Vai trò: QC, kiểm tra hướng và tổng hợp báo cáo. Tài khoản CVAT: `tuankkffdnc@gmail.com`.

## Phần việc được phân công

Em phụ trách khúc **15–24**, Job 109, và kiểm chéo phần của Quyến, khúc 0–4. Phần việc được phân cho em là tổng hợp KIEM_CHEO.md và báo cáo nhóm, rà số điểm trong cuboid, hướng, kích thước và trạng thái che khuất. Đoạn cuối có nhiều đối tượng gần nhau và xe Van đi ngang che xe đỗ nên cần theo dõi liên tục các frame.

## Kết quả của phần phụ trách

Khúc xuất 15–24 có 19 Track và 84 hộp, gồm frame gối 15. Kiểm tra toàn chuỗi hiện không phát hiện hộp non-occluded dưới 10 điểm, đổi lớp/kích thước theo gid hoặc bước nhảy hướng trên 15°. Các kết quả này không thay thế đánh giá độ khít và hướng mặt thực tế.

| Nội dung | Kết quả trong tệp hiện tại |
|---|---:|
| Cuboid Phase 1 | 84 |
| Track Phase 2 | 19 |
| Hộp hoạt động Phase 2 trong khúc xuất | 84 |

Bộ toàn chuỗi có 234 hộp và 27 gid. Hai lệnh kiểm tra cấu trúc Phase 1/2 đều báo 0 lỗi. Frame gối được tính trong từng tệp cá nhân, vì vậy không cộng thẳng số hộp hoặc Track của bốn người để suy ra tổng toàn chuỗi.

## Nhận xét

Điểm cần lưu ý trong vai trò này là kiểm tra nguyên nhân của lỗi, không chỉ làm cho số liệu vượt ngưỡng. Backup thiếu pose và hiệu chuẩn camera chuẩn, nên phạm vi 40 m chưa được xác minh chính xác bằng phép chiếu. Các kết luận về phần việc của thành viên cần được thành viên xác nhận trước khi nộp.

## Bằng chứng

Tệp của phần phụ trách: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`; bản lưu trong `nop_bai/p1/goc/4.json` và `nop_bai/p2/goc/4.json`. Phân công và kết quả chung ở [TEAM.md](../../TEAM.md), [KIEM_CHEO.md](../../KIEM_CHEO.md) và [báo cáo nhóm](group_report.md). Phạm vi xác nhận nguồn bản gốc và quá trình chỉnh sửa được ghi trong báo cáo nhóm.

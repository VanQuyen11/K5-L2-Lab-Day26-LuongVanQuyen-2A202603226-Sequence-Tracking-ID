# Báo cáo cá nhân — Phạm Việt Hoàng

MSSV: **2A202603254**. STT trong nhóm: **2**, tương ứng tệp `2.json`. Vai trò: Giữ guideline, kiểm tra lớp và kích thước. Tài khoản CVAT: `lbx_annotator2`.

## Phần việc được phân công

Em phụ trách khúc **4–9**, Job 107, và kiểm chéo phần của Linh, khúc 9–15. Phần việc được phân cho em là theo dõi QUYET_DINH.md, đối chiếu định nghĩa lớp và kiểm tra độ ổn định của kích thước. Các trường hợp trọng tâm là phân biệt Car với Van, người đang đạp xe với xe đạp dựng không người và xử lý xe buýt ngoài danh mục.

## Kết quả của phần phụ trách

Bản hiện tại giữ Van xanh rêu ở gid 12 và Cyclist ở gid 10. Xe buýt lớn đã được loại sau xác nhận. Khúc xuất 4–9 có 62 hộp, bao gồm frame 4 nhận từ phần bàn giao; Job 107 thực tế bắt đầu ở frame 5.

| Nội dung | Kết quả trong tệp hiện tại |
|---|---:|
| Cuboid Phase 1 | 62 |
| Track Phase 2 | 13 |
| Hộp hoạt động Phase 2 trong khúc xuất | 62 |

Bộ toàn chuỗi có 234 hộp và 27 gid. Hai lệnh kiểm tra cấu trúc Phase 1/2 đều báo 0 lỗi. Frame gối được tính trong từng tệp cá nhân, vì vậy không cộng thẳng số hộp hoặc Track của bốn người để suy ra tổng toàn chuỗi.

## Nhận xét

Điểm cần lưu ý trong vai trò này là kiểm tra nguyên nhân của lỗi, không chỉ làm cho số liệu vượt ngưỡng. Backup thiếu pose và hiệu chuẩn camera chuẩn, nên phạm vi 40 m chưa được xác minh chính xác bằng phép chiếu. Các kết luận về phần việc của thành viên cần được thành viên xác nhận trước khi nộp.

## Bằng chứng

Tệp của phần phụ trách: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`; bản lưu trong `nop_bai/p1/goc/2.json` và `nop_bai/p2/goc/2.json`. Phân công và kết quả chung ở [TEAM.md](../../TEAM.md), [KIEM_CHEO.md](../../KIEM_CHEO.md) và [báo cáo nhóm](group_report.md). Phạm vi xác nhận nguồn bản gốc và quá trình chỉnh sửa được ghi trong báo cáo nhóm.

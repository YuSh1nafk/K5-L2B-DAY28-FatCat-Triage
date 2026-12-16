# Thành viên và phân công · Day 28

- Tên nhóm: FatCat
- Mã nhóm dùng cho evalkit và giao diện: `FATCAT` (giữ nguyên đến lúc nộp)
- Số thành viên: 3

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Hoàng Duy Vương | 2A202603350 | **A** · Trưởng đánh giá + Trưởng báo cáo | T2–T3: `metrics_repro.md`, `slices.md` · T4: episode 1–13 · T6: `group_report.md`, `decision.md`, `present.pdf`, recall có trọng số · trình bày chính |
| Nguyen The Tung | 2A202603320 | **B** · Trưởng phân loại | T2: liệt kê episode seq 01–05 · T4: episode 14–26, hợp nhất `triage.json`, `sample40.json` · T5: kiểm ID và LiDAR từng dòng sửa · T6: bảng nguyên nhân, 3 phát hiện |
| Nguyen Huy Thien Hoa | | **C** · Trưởng sửa nhãn + Điều phối | T1: `TEAM.md`, mã nhóm · T3: lát khoảng đứt dữ liệu · T4: episode 27–40, gom track LBL · T5: `fixes.csv`, tag `fixes-d28` · T6: căn cứ sửa nhãn, tag `nop-d28` · giữ giờ và bảo mật cả buổi |

Phản biện chéo ở T4 (mỗi người 5 episode): A xem của B, B xem của C, C xem của A.

Chi tiết theo phút, luồng bàn giao và quy trình Git: [WORKFLOW.md](WORKFLOW.md).

## Vai chuẩn của bài (tham khảo)

| Mã | Vai trò | Dẫn chặng | Việc chính | Nhóm FatCat |
| --- | --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số | A |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số | B |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm | C |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` | A |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu | C |

Nhóm 3 người: Trưởng đánh giá kiêm Trưởng báo cáo (rảnh sau T3 nên dựng báo cáo sớm), Trưởng sửa nhãn kiêm Điều phối. Ở T4, chia 40 episode cho cả nhóm (13/13/14) và phản biện chéo ít nhất 5 episode của người khác mỗi người.

Điền tệp này trước phút 10. Dùng mã nhóm 2–24 ký tự gồm chữ in hoa không dấu, số, dấu - hoặc _. Giữ nguyên mã đến lúc nộp. Từng thành viên ghi phần đóng góp và điều đã học vào [mẫu báo cáo cá nhân](templates/individual_report.md).

# Báo cáo cá nhân · Day 28

- MSSV: 2A202603350
- Họ và tên: Hoàng Duy Vương
- Mã nhóm và vai trò: `FATCAT` — **A · Trưởng đánh giá (P1) + Trưởng báo cáo (P4)**

## Việc đã thực hiện

- **T1 (Phân công):** chia vai cho nhóm 3 người, viết `TEAM.md` và `WORKFLOW.md` (việc theo phút, chia 40 episode 13/13/14, vòng phản biện chéo A → B → C → A, quy trình Git, mốc kiểm).
- **T2 (Tái lập số liệu) → `ket-qua/metrics_repro.md`:**
  - Chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all`. Số nhóm đo khớp **8/8** số công bố: recall 83,4% (5683/6816) → 79,8% (5438/6816), precision 96,8% (5683/5869) → 95,9% (5438/5673), IDSW 49 → 94, Frag 207 → 225.
  - Thử đổi đúng một yếu tố mỗi lần: IoU 0,1 / 0,5 / 0,7 cho Δ recall −3,6 / −3,5 / −4,1 điểm; `--consecutive-idsw` cho IDSW 27 → 51. Kết luận: suy giảm không nhạy với cách đo.
- **T3 (Cắt lát) → `ket-qua/slices.md`:** cắt recall v1/v2 theo khoảng cách, class, số điểm LiDAR, vị trí trong sequence, khoảng đứt dữ liệu và lỗi đồng thời nhiều track; mọi ô có a/b. Tìm ra lát làm đổi kết luận: class 5 giảm 84,5% (441/522) → 44,3% (231/522), chiếm 210/245 TP bị mất.
- **T4 (Phân loại):** phân loại 13 episode #1–#13 trên `error_triage.html` (11 `id`, 1 `yaw`, 1 `cls`): SNS 5, LBL 4, MDL 2, PRC 2. Gửi `triage.json` phần mình cho B hợp nhất và phản biện chéo 5 episode của B.
- **T5–T6 (Báo cáo) → `report/team/group_report.md`, `ket-qua/decision.md`, `ket-qua/present.pdf`:**
  - Recall có trọng số (class 4–5 = 2, class 1–3 = 1): v1 83,5% (7231/8658) → v2 78,1% (6762/8658), Δ −5,4 điểm so với −3,6 của recall thường.
  - Viết báo cáo một trang (5 phát hiện), bảng quyết định (v2 Rework, v1 dùng tiếp, bộ nhãn Rework, seq 03 Hold, khoảng đứt Release) và 5 slide trình bày; trình bày chính ở T7.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** recall có trọng số v2 = 78,1%.
- **Cách kiểm:** tính lại bằng tay từ recall theo class trong `slices.md`: tử số (3787 + 202 + 125) × 1 + (1093 + 231) × 2 = 6762, mẫu số (4597 + 222 + 155) × 1 + (1320 + 522) × 2 = 8658. Tổng TP các class cộng lại đúng 5683 (v1) và 5438 (v2), khớp `python -m evalkit --metrics all`. Tổng hộp nhãn của mọi lát class, khoảng cách và số điểm đều cộng đúng 6816. Khi dùng trợ lý AI để tính lát, nhóm chỉ đọc số tổng hợp a/b chạy trên máy nhóm, rồi đối chiếu ô "Tất cả" với kết quả `evalkit`.
- **Điều đã học:** một chỉ số gộp có thể che mất nơi thật sự hỏng. Recall chỉ giảm 3,6 điểm, nhưng gần như toàn bộ phần giảm nằm ở một class; bỏ class 5 ra thì v2 chỉ kém v1 0,6 điểm (82,7% so với 83,3%). Ngược lại, các lát thấp ở **cả hai** bản (hộp < 8 điểm: 8,2% → 8,0%) cho thấy giới hạn của dữ liệu và nhãn, không phải lỗi của v2. Muốn quy lỗi cho mô hình phải so cùng hộp giữa hai bản, không chỉ nhìn mức thấp của một bản.

# Quyết định — Nhóm FatCat

> **Trạng thái: NHÁP T5.** Chốt sau khi có phân bố nguyên nhân từ `triage.json` (T4) và kết quả `fixes.csv` (T5).

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Rework** | Recall class 5 giảm 84,5% (441/522) → 44,3% (231/522), chiếm 210/245 TP bị mất. Với hộp class 5 gần và đủ điểm (≥ 20 điểm), v1 bắt 95,2% còn v2 chỉ 35,2%, nên dữ liệu không phải lý do. Recall có trọng số (class 4–5 = 2) giảm 83,5% → 78,1%. IDSW 49 → 94. Giảm ở cả 5 sequence, không nhạy với IoU 0,1–0,7 | Đội mô hình tìm nguyên nhân hồi quy class 5 (dữ liệu train, ánh xạ class, ngưỡng score) và cấu hình tracker. Phát hành lại khi recall class 5 ≥ 84% và recall các class khác không giảm quá 0,5 điểm so với v1, đo theo cùng giao thức. [CHỜ T4: số episode MDL trong mẫu] |
| Giữ v1 trong lúc chờ | **Release (tiếp tục dùng v1)** | v1 recall 83,4% (5683/6816), IDSW 49, không có hồi quy class 5 | Dùng v1 đến khi v2 đạt điều kiện trên |
| Bộ nhãn, các hộp 0 điểm LiDAR | **Hold** | 649 hộp nhãn 0 điểm (9,5% tổng số hộp), recall ~7% ở cả hai bản. Chưa tách được LBL (nhãn đặt sai chỗ) với SNS (vật bị che, ngoài tầm) | Đội nhãn rà các hộp 0 điểm ở khoảng cách < 30 m. Báo recall riêng cho hộp ≥ 8 điểm (v1 94,6%, v2 90,5%). [CHỜ T4/T5: số episode LBL, số thao tác sửa] |
| Bộ nhãn sequence_03 | **Hold** | Precision thấp ở cả hai bản: 86,4% (869/1006) → 85,1% (825/969), trong khi 4 sequence còn lại ≥ 97,5%. Có thể thiếu nhãn (dự đoán đúng vào vật không có nhãn) | Kiểm các episode `fp` có nhiều điểm của seq 03; bổ sung nhãn nếu xác nhận |
| Quy trình thu dữ liệu (khoảng đứt) | **Release** | Gần khoảng đứt không tệ hơn phần còn lại (Δ −4,2 so với −3,5); ngay sau khoảng đứt Δ −1,8 | Theo dõi riêng seq 03 và 04 quanh khoảng đứt (Δ −6,8 và −7,3, mẫu số nhỏ: 263 và 179) |

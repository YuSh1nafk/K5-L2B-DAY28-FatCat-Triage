# Báo cáo gửi đội mô hình — Nhóm FatCat

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

> **Trạng thái: NHÁP T5.** Các ô ghi `[CHỜ T4]` điền sau khi B hợp nhất `triage.json` (phút 90). Các ô `[CHỜ T5]` điền sau khi C chốt `fixes.csv` (phút 110).

## Kết luận ngắn (2 câu)

Recall v2 giảm 3,6 điểm phần trăm so với v1, và gần như toàn bộ phần giảm nằm ở class 5: 210 trên 245 TP bị mất, recall class 5 từ 84,5% xuống 44,3%, trong khi các class khác chỉ giảm 0,6 điểm. Suy giảm này có ở cả 5 sequence, nặng nhất ở vật gần và nhiều điểm, và không nhạy với ngưỡng IoU, nên đây là hồi quy của mô hình chứ không phải sai số đo.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683 / 6816 hộp nhãn), v2 = 79,8% (5438 / 6816 hộp nhãn). Chênh lệch = −3,6 điểm phần trăm (245 TP). Precision 96,8% (5683/5869) → 95,9% (5438/5673). Số nhóm đo khớp 8/8 số công bố; đổi IoU sang 0,1, 0,5 hoặc 0,7 thì mức giảm vẫn từ −3,5 đến −4,1 điểm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | [CHỜ T4] | 40 |
| LBL | [CHỜ T4] | 40 |
| SNS | [CHỜ T4] | 40 |
| PRC | [CHỜ T4] | 40 |

Giới hạn: mẫu 40 episode ưu tiên tối đa 24 episode `id`/`cls`/`yaw`/`size`, nên tỉ lệ nguyên nhân trong mẫu **không** đại diện cho tỉ lệ trong toàn bộ 245 TP bị mất. Nhóm chỉ quy phần chênh lệch theo **lát**, so cùng hộp nhãn giữa hai bản: class 5 chiếm 210/245 TP bị mất. Hộp < 8 điểm LiDAR (888 hộp) và ≥ 50 m (1456 hộp) có recall gần như không đổi giữa hai bản (8,2% → 8,0%; 74,5% → 74,4%), nên không góp vào phần suy giảm. Chưa đủ chứng cứ để quy phần chênh lệch cho từng mã nguyên nhân.

## Căn cứ sửa nhãn

[CHỜ T5 — C điền: số thứ tự thao tác trong `fixes.csv`, lý do, phép đo LiDAR đã kiểm; ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.]

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL — v2 bỏ sót class 5 | Recall class 5: 84,5% (441/522) → 44,3% (231/522). Với hộp class 5 có ≥ 20 điểm: 95,2% (300/315) → 35,2% (111/315); < 20 m: 91,7% → 26,5%; ≥ 50 m không đổi (54,7%). Giảm ở cả 5 sequence (−19,8 đến −48,3 điểm). Bỏ class 5 thì recall chỉ giảm 83,3% → 82,7% | Kiểm dữ liệu train và cấu hình class 5 của v2 (mất mẫu, đổi ánh xạ class, ngưỡng score riêng class). Thêm cổng kiểm recall theo class trước khi phát hành | Cao |
| 2 | MDL — tracker v2 đổi ID nhiều hơn | IDSW 49 → 94; chỉ đếm frame liền kề: 27 → 51. Frag 207 → 225. [CHỜ T4: số episode `id` gán MDL / tổng episode `id` trong mẫu] | So cấu hình liên kết track giữa v1 và v2; báo IDSW theo class | Cao |
| 3 | LBL / SNS — hộp nhãn ít hoặc không có điểm | 649 hộp nhãn 0 điểm (9,5%), recall 7,1% → 6,9%; < 8 điểm: 8,2% (73/888) → 8,0% (71/888). Thấp ở cả hai bản, không do v2. [CHỜ T4: số episode LBL / SNS] | Rà lại nhãn 0 điểm ở vật gần; tách vật ngoài tầm cảm biến khỏi mẫu số recall hoặc báo riêng | Trung bình |
| 4 | PRC — không phải nguyên nhân chính | Gần khoảng đứt (±2 frame) giảm −4,2 điểm, xa khoảng đứt −3,5; ngay sau khoảng đứt chỉ −1,8. Ngoại lệ: seq 03 (−6,8, mẫu số 263) và seq 04 (−7,3, mẫu số 179) | Kiểm riêng các frame quanh khoảng đứt của seq 03 và 04 | Thấp |

## Recall có trọng số theo class

Bộ dữ liệu chỉ đánh số class 1–5, không có tên class. Nhóm dùng bộ trọng số gợi ý trong hướng dẫn lab, **class 4–5 = 2, class 1–3 = 1**: coi class 4–5 là nhóm có mức nghiêm trọng cao hơn khi bỏ sót. Cùng bộ trọng số, cùng giao thức khớp (BEV IoU ≥ 0,3) cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 = (3808 + 202 + 125) × 1 + (1107 + 441) × 2 | 8658 = (4597 + 222 + 155) × 1 + (1320 + 522) × 2 | 83,5% |
| v2 | 6762 = (3787 + 202 + 125) × 1 + (1093 + 231) × 2 | 8658 | 78,1% |

So với recall thường, mức suy giảm v1 → v2 tăng từ −3,6 lên **−5,4 điểm phần trăm**, vì phần bị mất dồn vào class 5. Kiểm độ nhạy với bộ chỉ tăng trọng số class 5 (class 5 = 3, còn lại = 1): v1 83,5% (6565/7860), v2 75,1% (5900/7860), giảm −8,5 điểm. Kết luận "v2 tệ hơn" càng rõ khi class 5 được coi là quan trọng hơn. Nếu coach công bố tên class, nhóm sẽ xem lại lý do chọn trọng số.

IDSW báo riêng: v1 = 49, v2 = 94 lần đổi ID (chỉ frame liền kề: 27 → 51).

## Quyết định: Rework (nháp) — điều kiện: recall class 5 của v2 trở về ít nhất mức v1 (≥ 84%) mà recall các class khác không giảm

Chi tiết trong `ket-qua/decision.md`. Quyết định chốt sau khi có kết quả T4.

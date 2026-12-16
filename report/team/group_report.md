# Báo cáo gửi đội mô hình — Nhóm FatCat

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Recall v2 giảm 3,6 điểm phần trăm so với v1, và gần như toàn bộ phần giảm nằm ở class 5: 210 trên 245 TP bị mất, recall class 5 từ 84,5% xuống 44,3%, trong khi các class khác chỉ giảm 0,6 điểm. Đây là hồi quy của mô hình (có ở cả 5 sequence, nặng nhất ở vật gần và nhiều điểm, không nhạy với ngưỡng IoU); ngoài ra bộ nhãn có lỗi riêng (13/40 episode trong mẫu là LBL), nên v2 cần làm lại và nhãn cần rà song song.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683 / 6816 hộp nhãn), v2 = 79,8% (5438 / 6816 hộp nhãn). Chênh lệch = −3,6 điểm phần trăm (245 TP). Precision 96,8% (5683/5869) → 95,9% (5438/5673). Số nhóm đo khớp 8/8 số công bố; đổi IoU sang 0,1, 0,5 hoặc 0,7 thì mức giảm vẫn từ −3,5 đến −4,1 điểm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 13 (32,5%) | 40 |
| LBL | 13 (32,5%) | 40 |
| SNS | 11 (27,5%) | 40 |
| PRC | 3 (7,5%) | 40 |

Theo loại episode: `id` 19 episode (MDL 10, LBL 4, SNS 4, PRC 1); `miss` 12 (SNS 6, LBL 4, MDL 2); `fp` 4; `cls` 2; `size` 2; `yaw` 1. Cả 40 mục đều có bằng chứng bằng số.

Giới hạn: mẫu 40 lấy từ 1009 episode v2 và ưu tiên tối đa 24 episode `id`/`cls`/`yaw`/`size`, trong khi toàn bộ có 724 episode `miss`. Vì vậy tỉ lệ nguyên nhân trong mẫu **không** đại diện cho 245 TP bị mất và không dùng để quy phần chênh lệch. Nhóm chỉ quy chênh lệch theo **lát**, so cùng hộp nhãn giữa hai bản: class 5 chiếm 210/245 TP bị mất. Hộp < 8 điểm (888 hộp) và ≥ 50 m (1456 hộp) có recall gần như không đổi (8,2% → 8,0%; 74,5% → 74,4%), nên không góp vào phần suy giảm. Chưa đủ chứng cứ để quy phần chênh lệch cho từng mã nguyên nhân.

## Căn cứ sửa nhãn

`fixes.csv` có 30 thao tác (đủ hạn mức), rải đủ 5 sequence (seq 01: 6, seq 02: 8, seq 03: 5, seq 04: 5, seq 05: 6). Sửa theo điểm LiDAR, không theo dự đoán v2.

| Thao tác (số dòng) | Số lượng | Lý do và phép đo LiDAR đã kiểm |
| --- | --- | --- |
| `delete_label` (1–9) | 9 | Hộp nhãn không có điểm LiDAR nào ở mọi frame dù vật ở gần, không có đám điểm nào trong hộp: nhãn đặt chỗ không có vật. Khớp với lát 0 điểm (649 hộp, recall ~7% ở cả hai bản) |
| `set_yaw` (10–23) | 14 | Hướng nhãn lật khoảng 180° giữa hai frame liền nhau trong khi đám điểm và hướng di chuyển của track không đổi; đặt lại hướng theo trục dài của đám điểm |
| `set_class` (24–28) | 5 | Kích thước hộp và hình dạng đám điểm không hợp với class của nhãn; 3 thao tác đặt lại về class 5, 1 về class 2, 1 về class 4 |
| `set_size` (29–30) | 2 | Kích thước nhãn nhảy đột ngột giữa các frame so với phần còn lại của track; đặt lại theo kích thước ổn định của đám điểm |

Phần chất lượng nhãn khôi phục: ghi khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL — v2 bỏ sót class 5 | Recall class 5: 84,5% (441/522) → 44,3% (231/522). Hộp class 5 có ≥ 20 điểm: 95,2% (300/315) → 35,2% (111/315); < 20 m: 91,7% → 26,5%; ≥ 50 m không đổi (54,7%). Giảm ở cả 5 sequence (−19,8 đến −48,3 điểm). Bỏ class 5 thì recall chỉ giảm 83,3% → 82,7%. Trong mẫu, 3/5 episode class 5 gán MDL | Kiểm dữ liệu train và cấu hình class 5 của v2 (mất mẫu, đổi ánh xạ class, ngưỡng score riêng class). Thêm cổng kiểm recall theo class trước khi phát hành | Cao |
| 2 | MDL — tracker v2 đổi ID nhiều hơn | IDSW 49 → 94; chỉ đếm frame liền kề: 27 → 51. Frag 207 → 225. Trong mẫu: 10/19 episode `id` là MDL (nhãn ổn định, đủ điểm, v1 không đổi ID); 9 còn lại là LBL 4, SNS 4, PRC 1 | So cấu hình liên kết track giữa v1 và v2; báo IDSW theo class | Cao |
| 3 | LBL — lỗi bộ nhãn | 13/40 episode là LBL. 649 hộp nhãn 0 điểm (9,5%), recall 7,1% → 6,9% ở cả hai bản. Đã sửa 30 thao tác: 9 xóa hộp rỗng, 14 lật hướng, 5 sửa class, 2 sửa kích thước | Đội nhãn rà các hộp 0 điểm và hướng lật 180°; thêm kiểm tự động cho nhãn có điểm = 0 và yaw nhảy > 90° | Trung bình |
| 4 | SNS — vật xa, ít điểm | 11/40 episode là SNS (6 `miss`). Hộp < 8 điểm: 8,2% (73/888) → 8,0% (71/888); ≥ 50 m: 74,5% → 74,4%. Không do v2 | Báo recall riêng cho hộp ≥ 8 điểm (v1 94,6%, v2 90,5%) để không lẫn giới hạn cảm biến với lỗi mô hình | Thấp |
| 5 | PRC — không phải nguyên nhân chính | Chỉ 3/40 episode. Gần khoảng đứt (±2 frame) giảm −4,2 điểm, xa khoảng đứt −3,5; ngay sau khoảng đứt chỉ −1,8. 2/3 episode PRC ở seq 04, nơi gần khoảng đứt giảm −7,3 (mẫu số 179) | Kiểm riêng các frame quanh khoảng đứt của seq 03 và 04 | Thấp |

## Recall có trọng số theo class

Bộ dữ liệu chỉ đánh số class 1–5, không có tên class. Nhóm dùng bộ trọng số gợi ý trong hướng dẫn lab, **class 4–5 = 2, class 1–3 = 1**: coi class 4–5 là nhóm có mức nghiêm trọng cao hơn khi bỏ sót. Cùng bộ trọng số, cùng giao thức khớp (BEV IoU ≥ 0,3) cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 = (3808 + 202 + 125) × 1 + (1107 + 441) × 2 | 8658 = (4597 + 222 + 155) × 1 + (1320 + 522) × 2 | 83,5% |
| v2 | 6762 = (3787 + 202 + 125) × 1 + (1093 + 231) × 2 | 8658 | 78,1% |

So với recall thường, mức suy giảm v1 → v2 tăng từ −3,6 lên **−5,4 điểm phần trăm**, vì phần bị mất dồn vào class 5. Kiểm độ nhạy với bộ chỉ tăng trọng số class 5 (class 5 = 3, còn lại = 1): v1 83,5% (6565/7860), v2 75,1% (5900/7860), giảm −8,5 điểm. Kết luận "v2 tệ hơn" càng rõ khi class 5 được coi là quan trọng hơn.

IDSW báo riêng: v1 = 49, v2 = 94 lần đổi ID (chỉ frame liền kề: 27 → 51).

## Quyết định: Rework — điều kiện: recall class 5 của v2 ≥ 84% và recall các class khác không giảm quá 0,5 điểm so với v1, đo theo cùng giao thức

Trong lúc chờ, tiếp tục dùng v1. Chi tiết trong `ket-qua/decision.md`.

# Cắt lát — Nhóm FatCat

Mỗi ô recall ghi tỉ lệ và tử số / mẫu số. Cùng tập 6816 hộp nhãn cho v1 và v2. Một hộp được tính vào tử số khi `lab_match >= 0` (BEV IoU ≥ 0,3, khớp tham lam, không xét class). Cách tính giống ví dụ mục 5 của `docs/lab-day28.html`, chạy bằng `load_seq` + `match_all` cho cả 5 sequence. Khoảng cách là khoảng cách BEV từ tâm hộp nhãn tới xe ego. Số điểm lấy từ cột `n_points`, dòng `src=label` của `support.csv`. Δ là v2 − v1, đơn vị điểm phần trăm. “Mất” là số TP v1 có mà v2 không có (tổng: 245).

## Bảng lát chính

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| Tất cả | 5 sequence | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 | Mất 245 TP |
| Khoảng cách 0–10 m | dist < 10 m | 92,3% (492/533) | 91,2% (486/533) | −1,1 | Gần như không đổi |
| Khoảng cách 10–20 m | 10 ≤ dist < 20 | 89,2% (1044/1171) | 80,8% (946/1171) | −8,4 | Giảm mạnh nhất theo khoảng cách, mất 98 TP |
| Khoảng cách 20–30 m | | 84,8% (1077/1270) | 79,1% (1004/1270) | −5,7 | Mất 73 TP |
| Khoảng cách 30–50 m | | 83,2% (1985/2386) | 80,4% (1919/2386) | −2,8 | Mất 66 TP |
| Khoảng cách ≥ 50 m | | 74,5% (1085/1456) | 74,4% (1083/1456) | −0,1 | Thấp ở cả hai bản, không đổi |
| Class 1 | `cls = 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 | |
| Class 2 | `cls = 2` | 91,0% (202/222) | 91,0% (202/222) | 0,0 | |
| Class 3 | `cls = 3` | 80,6% (125/155) | 80,6% (125/155) | 0,0 | |
| Class 4 | `cls = 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 | |
| **Class 5** | `cls = 5` | **84,5% (441/522)** | **44,3% (231/522)** | **−40,2** | **Mất 210 / 245 TP (86%)** |
| 0 điểm LiDAR | `n_points = 0` | 7,1% (46/649) | 6,9% (45/649) | −0,2 | Thấp ở cả hai bản |
| < 8 điểm LiDAR | `n_points < 8` | 8,2% (73/888) | 8,0% (71/888) | −0,2 | Thấp ở cả hai bản |
| 8–19 điểm | | 93,8% (1010/1077) | 91,5% (985/1077) | −2,3 | |
| 20–49 điểm | | 91,5% (1353/1479) | 85,3% (1262/1479) | −6,2 | |
| ≥ 50 điểm | | 96,3% (3247/3372) | 92,5% (3120/3372) | −3,8 | Vật “dễ” mà v2 vẫn mất 127 TP |
| Gần khoảng đứt dữ liệu | frame g−2…g+1 quanh mỗi khoảng đứt g (±2 frame) | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 | Giảm ngang mức chung |
| Xa khoảng đứt | còn lại | 82,2% (4715/5739) | 78,7% (4515/5739) | −3,5 | |
| Ngay sau khoảng đứt | frame g…g+2 | 85,5% (703/822) | 83,7% (688/822) | −1,8 | Không tệ hơn phần còn lại |
| (Nhóm chọn) Gần và đủ điểm | dist < 20 m **và** ≥ 20 điểm | 97,4% (1513/1553) | 91,0% (1414/1553) | −6,4 | Vùng mô hình phải bắt được, v2 mất 99 TP |
| (Nhóm chọn) Khác class 5 | `cls ≠ 5` | 83,3% (5242/6294) | 82,7% (5207/6294) | −0,6 | **Bỏ class 5 thì gần như không suy giảm** |
| (Nhóm chọn) Khác class 5, ≥ 8 điểm | `cls ≠ 5` và `n_points ≥ 8` | 94,6% (5177/5470) | 94,0% (5142/5470) | −0,6 | |

## Đào sâu class 5

| Lát | Recall v1 (a/b) | Recall v2 (a/b) | Δ |
| --- | --- | --- | --- |
| Class 5 · sequence_01 | 87,4% (132/151) | 39,1% (59/151) | −48,3 |
| Class 5 · sequence_02 | 88,9% (96/108) | 41,7% (45/108) | −47,2 |
| Class 5 · sequence_03 | 74,5% (70/94) | 36,2% (34/94) | −38,3 |
| Class 5 · sequence_04 | 80,8% (59/73) | 38,4% (28/73) | −42,5 |
| Class 5 · sequence_05 | 87,5% (84/96) | 67,7% (65/96) | −19,8 |
| Class 5 · < 20 m | 91,7% (121/132) | 26,5% (35/132) | −65,2 |
| Class 5 · 20–50 m | 88,6% (279/315) | 49,2% (155/315) | −39,4 |
| Class 5 · ≥ 50 m | 54,7% (41/75) | 54,7% (41/75) | 0,0 |
| Class 5 · ≥ 20 điểm | 95,2% (300/315) | 35,2% (111/315) | −60,0 |

Class 5 giảm ở **cả 5 sequence**, giảm mạnh nhất ở vật **gần và nhiều điểm** (< 20 m: −65,2; ≥ 20 điểm: −60,0). Ở ≥ 50 m thì không đổi. Đây là dấu hiệu của **MDL**: dữ liệu đủ (nhiều điểm, gần) và cùng nhãn đó v1 bắt được 95,2%. Giả thuyết còn lại cần kiểm ở T4: nhãn class 5 bị gán sai class (LBL cls) hoặc track class 5 ngắn bất thường. Phép đo phân biệt: xem episode `cls` và độ dài track class 5 trong mẫu 40.

## Phân tích theo thời gian

Khoảng đứt dữ liệu (frame có `ego.T = None`): seq 01 không có; seq 02: 28, 49, 52; seq 03: 5, 21; seq 04: 4, 7; seq 05: 3, 20, 26, 29, 36.

| Khối frame (5 sequence gộp) | Recall v1 (a/b) | Recall v2 (a/b) | Δ |
| --- | --- | --- | --- |
| 00–09 | 91,1% (1230/1350) | 86,9% (1173/1350) | −4,2 |
| 10–19 | 85,0% (1197/1408) | 80,8% (1137/1408) | −4,3 |
| 20–29 | 80,4% (1152/1433) | 75,4% (1081/1433) | −5,0 |
| 30–39 | 88,5% (656/741) | 86,5% (641/741) | −2,0 |
| 40–49 | 69,3% (691/997) | 66,9% (667/997) | −2,4 |
| 50–59 | 85,3% (757/887) | 83,3% (739/887) | −2,0 |

| Vị trí trong sequence | Recall v1 (a/b) | Recall v2 (a/b) | Δ |
| --- | --- | --- | --- |
| Đầu (frame 0–19) | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 |
| Giữa (20–39) | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 |
| Cuối (40–59) | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 |

| Gần / xa khoảng đứt theo sequence | Recall v1 (a/b) | Recall v2 (a/b) | Δ |
| --- | --- | --- | --- |
| seq 02 gần | 91,9% (114/124) | 88,7% (110/124) | −3,2 |
| seq 02 xa | 91,4% (873/955) | 86,0% (821/955) | −5,4 |
| seq 03 gần | 82,9% (218/263) | 76,0% (200/263) | −6,8 |
| seq 03 xa | 73,0% (651/892) | 70,1% (625/892) | −2,9 |
| seq 04 gần | 89,9% (161/179) | 82,7% (148/179) | −7,3 |
| seq 04 xa | 76,3% (949/1243) | 74,3% (923/1243) | −2,1 |
| seq 05 gần | 93,0% (475/511) | 91,0% (465/511) | −2,0 |
| seq 05 xa | 82,2% (811/987) | 80,6% (796/987) | −1,5 |

**Lỗi đồng thời nhiều track:** số frame (trên 300) có ít nhất k hộp nhãn bị bỏ sót.

| k | v1 | v2 |
| --- | --- | --- |
| ≥ 3 hộp | 132 / 300 | 171 / 300 |
| ≥ 5 hộp | 72 / 300 | 103 / 300 |
| ≥ 8 hộp | 46 / 300 | 58 / 300 |

Số frame mà v2 bỏ sót thêm ≥ 3 hộp so với v1: seq 01: 9 frame, seq 02: 6, seq 03: 5, seq 04: 6, seq 05: 1. Các frame này rải ở nhiều khối (0–9, 10–29, 40–49), không dồn quanh khoảng đứt.

Nhận xét:
- Khối 40–49 có recall thấp nhất ở **cả hai bản** (69,3% và 66,9%), nhưng Δ chỉ −2,4. Vấn đề có sẵn từ v1 (dữ liệu, nhãn hoặc cảnh khó), không phải do v2.
- Gần khoảng đứt **không** tệ hơn xa khoảng đứt khi gộp (85,7% so với 78,7% ở v2). Ngay sau khoảng đứt Δ chỉ −1,8. PRC không giải thích được phần lớn suy giảm. Ngoại lệ cần kiểm ở T4: seq 03 và seq 04 gần khoảng đứt giảm −6,8 và −7,3 (mẫu số 263 và 179, mất 18 và 13 TP).

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5**: 84,5% (441/522) → 44,3% (231/522), −40,2 điểm phần trăm, chiếm **210 / 245 TP bị mất (86%)**. Bỏ class 5 ra, recall chỉ giảm 83,3% → 82,7% (−0,6). Đây là **lát làm thay đổi kết luận**: “v2 kém hơn toàn diện” thực chất là “v2 hỏng gần như riêng ở class 5”, và hỏng nặng nhất ở vật gần, nhiều điểm. Lát 10–20 m (−8,4) và “gần và đủ điểm” (−6,4) giảm mạnh cũng chủ yếu vì class 5 tập trung ở dải này.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **< 8 điểm LiDAR**: 8,2% (73/888) → 8,0% (71/888). Riêng 0 điểm: 7,1% (46/649) → 6,9% (45/649). 649 hộp nhãn không có điểm nào (9,5% tổng hộp nhãn), là ứng viên **LBL** (hộp nhãn không có vật) hoặc **SNS** (vật bị che, ngoài tầm). Nếu loại các hộp này, recall v1 lên 94,6% (5610/5928).
- **≥ 50 m**: 74,5% → 74,4%, không đổi. Ứng viên **SNS**.
- **Khối frame 40–49**: 69,3% → 66,9%. Cần xem bản đồ nhiệt ở T4 để biết là LBL hay SNS.
- **Precision seq 03** thấp ở cả hai bản (86,4% → 85,1%, xem `metrics_repro.md`). Ứng viên LBL (thiếu nhãn) hơn là MDL.

## Gợi ý cho T4

1. Episode class 5, gần, nhiều điểm, v1 bắt được: nghiêng MDL. Ghi kèm số điểm, khoảng cách và trạng thái v1 cùng frame.
2. Episode trên hộp nhãn 0 điểm: nghiêng LBL nếu vật gần và quanh đó có điểm, SNS nếu xa hoặc bị che.
3. Episode gần khoảng đứt ở seq 03 và seq 04: kiểm PRC bằng so sánh số track lỗi quanh khoảng đứt với frame khác.
4. Không gán hàng loạt: class 5 cũng có thể có episode LBL (`cls` sai).

---

Ghi chú: số liệu trên do trợ lý AI (Claude) tính trên máy của nhóm bằng `evalkit`. Chỉ số tổng hợp a/b được đọc ra, không có dữ liệu từng hộp nào rời khỏi máy. Cách kiểm lại: ô “Tất cả” khớp với `python -m evalkit --metrics all`, và tổng các lát class, khoảng cách, số điểm đều cộng đúng 6816 hộp nhãn.

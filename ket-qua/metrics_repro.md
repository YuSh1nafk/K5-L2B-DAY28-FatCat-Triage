# Tái lập số liệu — Nhóm FatCat

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

Phép thử thêm (đổi đúng một yếu tố mỗi lần):

```
python -m evalkit --metrics all --v1 --iou 0.5     python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --v1 --iou 0.1     python -m evalkit --metrics all --iou 0.1
python -m evalkit --metrics all --v1 --iou 0.7     python -m evalkit --metrics all --iou 0.7
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 | 5683 / 6816 | Khớp. Cùng giao thức: IoU ≥ 0,3, tham lam, không xét class, cộng a/b rồi chia |
| Recall | v2 | 79,8% | 79,8% | 0 | 5438 / 6816 | Khớp. Cùng tập 6816 hộp nhãn cho cả hai bản, nên v2 mất 245 TP |
| Precision | v1 | 96,8% | 96,8% | 0 | 5683 / 5869 | Khớp |
| Precision | v2 | 95,9% | 95,9% | 0 | 5438 / 5673 | Khớp. v2 ít hộp dự đoán hơn v1 196 hộp |
| IDSW | v1 | 49 | 49 | 0 | 49 lần đổi ID | Đếm mọi lần pred ID khác lần khớp trước trên cùng track nhãn, kể cả khi có frame trống ở giữa |
| IDSW | v2 | 94 | 94 | 0 | 94 lần đổi ID | Như trên. Nếu chỉ đếm khi lần khớp trước ở frame liền kề (`--consecutive-idsw`): v1 = 27, v2 = 51 |
| Frag | v1 | 207 | 207 | 0 | 207 lần đứt | Mỗi track nhãn: số đoạn khớp liên tiếp − 1, cộng 5 sequence |
| Frag | v2 | 225 | 225 | 0 | 225 lần đứt | Như trên |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện.

**Nhận xét:** số của nhóm khớp đúng số công bố ở cả 8 ô, nên suy giảm v1 → v2 không đến từ cách đo. Recall giảm 3,6 điểm phần trăm (245 / 6816 hộp nhãn). IDSW gần gấp đôi theo cả hai cách đếm (49 → 94; chỉ frame liền kề: 27 → 51).

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |

Cả 5 sequence đều giảm recall, từ −1,7 (seq 05, mất 25 TP) đến −5,2 điểm phần trăm (seq 02, mất 56 TP). Precision của sequence_03 thấp ở cả hai bản (86,4% và 85,1%), trong khi 4 sequence còn lại ≥ 97,5%, nên vấn đề precision của seq 03 có từ v1.

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (mặc định `evalkit`, đúng giao thức công bố).
- Cách khớp: tham lam theo từng frame, cặp IoU cao nhất nhận trước, mỗi hộp khớp tối đa một lần.
- Có xét class không: không. Một hộp nhãn class 5 khớp với dự đoán class khác vẫn tính TP.
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia. Trung bình 5 recall theo sequence cũng ra gần bằng (v1 83,3%, v2 79,7%), vì các sequence có cỡ tương đương.
- Không có số nào lệch công bố. Phép thử độ nhạy:

| Phép thử | Recall v1 | Recall v2 | Δ recall | IDSW v1 → v2 | Kết luận |
| --- | --- | --- | --- | --- | --- |
| IoU ≥ 0,1 | 83,7% (5704/6816) | 80,1% (5459/6816) | −3,6 | 51 → 96 | Không đổi |
| IoU ≥ 0,3 (công bố) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 | 49 → 94 | — |
| IoU ≥ 0,5 | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 | 48 → 92 | Không đổi |
| IoU ≥ 0,7 | 70,3% (4792/6816) | 66,2% (4509/6816) | −4,1 | 47 → 87 | Recall cả hai bản giảm mạnh (hộp lệch nhẹ), khoảng cách v1–v2 gần như giữ nguyên |
| `--consecutive-idsw` | 83,4% | 79,8% | −3,6 | 27 → 51 | IDSW vẫn gần gấp đôi |

Kết luận: suy giảm recall khoảng 3,5–4 điểm phần trăm và IDSW gần gấp đôi **không nhạy với ngưỡng IoU hay cách đếm IDSW**. Đây là thay đổi thật giữa hai bản, không phải sai số đo. Nguyên nhân gốc xét ở `slices.md` và T4.

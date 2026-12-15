# Phân công và workflow · Day 28 · Nhóm FatCat (3 người)

Tệp này chia việc cho ba thành viên A (Hoàng Duy Vương), B (Nguyen The Tung), C (Nguyen Huy Thien Hoa) trong [TEAM.md](TEAM.md) theo từng phút của buổi 180′, kèm luồng bàn giao tệp và quy trình Git. Ai giữ tệp nào thì chỉ người đó commit tệp đó, để không xung đột.

## 1. Ai làm gì

| Người | Vai (theo mã chuẩn) | Giữ tệp (chỉ người này commit) |
| --- | --- | --- |
| **A** | Trưởng đánh giá (P1) + Trưởng báo cáo (P4) | `ket-qua/metrics_repro.md`, `ket-qua/slices.md`, `report/team/group_report.md`, `ket-qua/decision.md`, `ket-qua/present.pdf` |
| **B** | Trưởng phân loại (P2) | `ket-qua/triage.json`, `ket-qua/sample40.json` |
| **C** | Trưởng sửa nhãn (P3) + Điều phối (P5) | `TEAM.md`, `ket-qua/fixes.csv`, tag `fixes-d28`, `nop-d28` |

Mỗi người tự giữ `report/team/<MSSV>_<HoTen>.md` và exit ticket của mình.

**Vì sao chia vậy:** A xong số liệu ở phút 45, nên có thời gian dựng báo cáo dần qua T4–T5. C ít việc trước T5 nên kiêm giữ giờ và tag. B tập trung vào T4, chặng nặng nhất (30 điểm).

## 2. Luồng công việc

```mermaid
flowchart LR
  T1["T1 · 0–10′<br/>C: TEAM.md, mã nhóm<br/>B: lấy mẫu 40"]
  T2["T2 · 10–30′<br/>A: metrics v1/v2<br/>B: episodes seq 01–05<br/>C: đọc thẻ 4, fixes.csv"]
  T3["T3 · 30–45′<br/>A: slices.md<br/>C: lát khoảng đứt<br/>B: giả thuyết bản đồ nhiệt"]
  T4["T4 · 45–90′<br/>13/13/14 episode mỗi người<br/>phản biện chéo 5<br/>B: hợp nhất triage.json"]
  T5["T5 · 90–110′<br/>C: fixes.csv ≤ 30<br/>B: kiểm ID, LiDAR<br/>A: viết báo cáo"]
  T6["T6 · 110–135′<br/>A: báo cáo, decision, slide<br/>Cả nhóm: báo cáo cá nhân"]
  T7["T7 · 135–180′<br/>A trình bày<br/>exit ticket cá nhân"]
  T1 --> T2 --> T3 --> T4 --> T5 --> T6 --> T7
  T4 -- "track LBL" --> T5
  T2 -- "số gộp a/b" --> T6
  T3 -- "lát đổi kết luận" --> T6
  T4 -- "phân bố MDL/LBL/SNS/PRC" --> T6
  T5 -. "tag fixes-d28 · phút 110" .-> G[(GitHub)]
  T6 -. "tag nop-d28 · phút 135" .-> G
```

## 3. Chi tiết từng chặng

### T1 · 0–10′ · Nhóm, vai trò

| Ai | Việc | Xong khi |
| --- | --- | --- |
| C | Điền họ tên, MSSV vào `TEAM.md`, chốt mã `FATCAT`, commit | `TEAM.md` đã push |
| Cả nhóm | Clone repo, `pip install -r requirements.txt`, giải nén `student_pack/`, `python check_setup.py` | Cả 3 máy in “Sẵn sàng.” |
| B | Mở `error_triage.html`, nhập `FATCAT`, bấm **Lấy mẫu 40 episode**; chạy `python -m evalkit --sample FATCAT` | Hai mẫu trùng nhau |

### T2 · 10–30′ · Tái lập số liệu

| Ai | Việc |
| --- | --- |
| A | `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all`. Ghi recall, precision, IDSW, Frag gộp và theo sequence, **luôn có tử số / mẫu số**. So với số công bố (83,4% → 79,8%, IDSW 49 → 94). Nếu lệch, thử `--iou 0.5`, `--consecutive-idsw` để giải thích bằng giao thức đo |
| B | `python -m evalkit --episodes sequence_01` … `_05`, ghi số episode theo loại mỗi sequence, gửi A |
| C | Đọc thẻ 4 (bảng sửa nhãn), quy tắc 30 thao tác, định dạng `templates/fixes.csv`. Phút 28 nhắc A commit |

### T3 · 30–45′ · Cắt lát và thời gian

| Ai | Việc |
| --- | --- |
| A | `slices.md` ≥ 4 lát (gợi ý: gần/xa, số điểm LiDAR, class, vị trí trong sequence), mỗi ô a/b, chỉ ra **lát làm đổi kết luận** |
| C | Lát theo khoảng đứt dữ liệu: tỉ lệ lỗi ±2 frame quanh khoảng đứt so với phần còn lại, gửi A |
| B | Xem bản đồ nhiệt (thẻ 2) từng sequence, ghi giả thuyết hình dạng PRC / LBL / MDL / SNS, chia sẻ trước T4 |

### T4 · 45–90′ · Phân loại 40 episode

**Chia mẫu** theo thứ tự trong `sample40.json`:

| Người | Episode | Phản biện chéo 5 episode của |
| --- | --- | --- |
| A | 1–13 | B |
| B | 14–26 | C |
| C | 27–40 | A |

| Phút | Việc |
| --- | --- |
| 45–72 | Mỗi người gán phần mình trong `error_triage.html`. Mỗi `evidence` **có số**: số điểm trong hộp, khoảng cách (m), IoU, frame so với khoảng đứt, v1 có lỗi cùng frame không. Không gán hàng loạt theo loại lỗi |
| 72 | A và C **xuất `triage.json` phần mình**, gửi B qua kênh nội bộ |
| 72–80 | Phản biện chéo: mở 5 episode của người kế tiếp, ghi chỗ không đồng ý và phép đo phân biệt |
| 80–85 | B nhập từng phần vào bản nhóm, xử lý cảnh báo trùng, chốt mã episode tranh chấp. C gom danh sách track **LBL** thành hàng đợi sửa nhãn |
| 85–90 | B kiểm “Đã gán 40/40”, “có số 40/40”, xuất `triage.json` + `sample40.json`, commit, gửi coach |

**Khi bất đồng:** giữ mã có số đo mạnh hơn. Nếu chưa đủ, chọn mã tạm, ghi cả hai giả thuyết và phép đo phân biệt trong `evidence`.

### T5 · 90–110′ · Sửa nhãn (nộp một lần)

| Ai | Việc |
| --- | --- |
| C | Sắp hàng đợi LBL theo mức ảnh hưởng (track dài, nhiều frame lỗi trước). Sửa ở thẻ 4, ≤ 30 thao tác, mỗi dòng ghi căn cứ LiDAR. **Không sửa cho khớp v2** |
| B | Kiểm từng dòng: điểm LiDAR có ủng hộ kích thước / hướng / class mới không; nếu tách/gộp track, rà ID ở các dòng sau |
| A | Viết nháp `group_report.md` từ số T2–T4; chọn trọng số class và tính recall có trọng số cho v1, v2 |
| C | Phút 105 khóa sửa → kiểm bảng không còn dòng lỗi → xuất → commit `ket-qua/fixes.csv` → `git tag fixes-d28` → `git push origin fixes-d28` **trước phút 110** |

### T6 · 110–135′ · Báo cáo và quyết định

| Ai | Việc |
| --- | --- |
| A | Hoàn thiện `group_report.md` (1 trang): kết luận 2 câu, bảng nguyên nhân, ≥ 3 phát hiện có bằng chứng số + khuyến nghị, giới hạn khi quy recall cho nguyên nhân, recall có trọng số (cùng bộ trọng số v1/v2, IDSW riêng). `decision.md`: Release / Hold / Rework **có điều kiện**. Xuất `present.pdf` 5 slide, không ảnh BEV hay bản đồ nhiệt |
| B | Điền bảng MDL/LBL/SNS/PRC và 3 phát hiện tiêu biểu vào báo cáo (gửi A, A commit) |
| C | Viết mục “Căn cứ sửa nhãn” (gửi A, A commit) |
| Cả 3 | Sao chép `templates/individual_report.md` → `report/team/<MSSV>_<HoTen>.md`, xong **trước phút 130** |
| C | Phút 130–135: so tệp với [SUBMISSION.md](SUBMISSION.md#hồ-sơ-nhóm), kiểm bảo mật, commit, `git tag nop-d28`, push tag và nhánh |

### T7 · 135–180′ · Trình bày và exit ticket

- A trình bày (6′). Chất vấn (2′): số liệu → A, nguyên nhân → B, sửa nhãn → C.
- Phút 175–180: **từng người** làm exit ticket theo `templates/exit_ticket.md`, gửi qua kênh coach.

## 4. Quy trình Git

- Một nhánh nộp: `main`. Mỗi người chỉ `git add` **tệp mình giữ** (bảng mục 1) nên không xung đột.
- Trước mỗi commit: `git pull --rebase`, `git status --short`, `git diff --cached --name-only`. Không stage `student_pack/`, ảnh chụp, bản xuất tạm.
- Commit sau mỗi mốc (phút 30, 45, 90, 110, 135), thông điệp dạng `T2: metrics_repro v1/v2`.
- Chỉ C tạo và push tag.

## 5. Mốc kiểm (C giữ đồng hồ)

| Phút | C kiểm | Nếu trễ |
| --- | --- | --- |
| 10 | `TEAM.md` đã push, cả nhóm “Sẵn sàng.” | Bắt đầu T2 trên máy đã sẵn sàng |
| 30 | `metrics_repro.md` có v1, v2, a/b | A commit bản dở, bổ sung ở T3 |
| 45 | `slices.md` ≥ 4 lát | Sang T4 đúng giờ, vì T4 nặng điểm nhất |
| 72 | A, C đã gửi phần triage cho B | Gửi phần đã gán, chia lại phần thiếu |
| 90 | 40/40 gán, 40/40 có số | Ưu tiên “có số” hơn đổi mã |
| 105 | Khóa sửa nhãn | — |
| 110 | Tag `fixes-d28` trên GitHub | **Mốc cứng** |
| 130 | Đủ 3 báo cáo cá nhân | Nhắc từng người |
| 135 | Tag `nop-d28` trên GitHub, coach đọc được | **Mốc cứng** |

## Phần nâng cao (tùy chọn, +10)

Với 3 người, chỉ làm nếu T6 xong trước phút 125. B (rảnh nhất sau T5) viết `ket-qua/cvat_features.md`: ≥ 5 tính năng, mỗi cái có seq/track/episode kèm số, dựa trên khó khăn gặp ở T4–T5.

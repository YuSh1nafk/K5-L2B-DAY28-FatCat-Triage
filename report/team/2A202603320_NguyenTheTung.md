# Báo cáo cá nhân · Day 28

- MSSV: 2A202603320
- Họ và tên: Nguyen The Tung
- Mã nhóm và vai trò: `FATCAT` — **B · Trưởng phân loại (P2)**

## Việc đã thực hiện

- **T1–T2 (Lấy mẫu & thống kê episode):**
  - Thiết lập môi trường, chạy `python check_setup.py` (`Sẵn sàng.`), sinh mẫu cố định 40 episode qua `python -m evalkit --sample FATCAT` → `ket-qua/sample40.json` (`cls 2, fp 4, id 19, miss 12, size 2, yaw 1` trên tổng `1009` episode của 5 sequence `v2`).
  - Thống kê phân bố episode theo sequence: `sequence_01` (`210`), `sequence_02` (`119`), `sequence_03` (`249`), `sequence_04` (`217`), `sequence_05` (`214`).
- **T3–T4 (Phân loại 40 episode & hợp nhất nhóm):**
  - Trực tiếp kiểm tra trên `error_triage.html` (BEV + đồ thị điểm LiDAR) và phân loại `13` episode phụ trách (`#14–#26`, gồm `5 LBL, 8 MDL`).
  - Hợp nhất phần bài của cả 3 thành viên (`#1–#13` từ `P1`, `#14–#26` từ `B`, `#27–#40` từ `P3`) và kiểm tra định dạng/bằng chứng số (`40/40` mục hợp lệ và có con số trong `evidence`) → `ket-qua/triage.json`.
  - Kết quả phân bố nguyên nhân gốc trên mẫu 40 episode: `MDL: 13`, `LBL: 13`, `SNS: 11`, `PRC: 3`.
- **T5–T6 (Chuyển giao sửa nhãn & tổng hợp):**
  - Chuyển danh sách `13` episode gán `LBL` (nhiều ca `id`, `size`, `cls`, `fp`, `miss`) cho Trưởng sửa nhãn (`C`) lập hàng đợi `fixes.csv`, và gửi bảng nguyên nhân + 3 phát hiện tiêu biểu cho Trưởng báo cáo (`A`) đưa vào `report/team/group_report.md`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:**
  - Chạy `python check_setup.py` và `python -m pytest -q tests` (`9 passed`) để xác nhận giao thức `evalkit` khớp với `error_triage.html` và báo cáo của đội mô hình.
  - Kiểm tra chéo 3 tệp `triage` của nhóm trước khi hợp nhất: rà soát toàn bộ `40/40` mục có `root_cause ∈ {LBL, MDL, SNS, PRC}` và `evidence` có ít nhất một con số; đối chiếu trực tiếp các ca bất đồng trên khung BEV (`Phạm vi = 15 m / 60 m`) và đồ thị số điểm LiDAR theo frame.
  - Khi dùng trợ lý AI cục bộ để đối chiếu chỉ số tổng hợp từ `evalkit` và rà soát trùng lặp tệp JSON, nhóm đã tự mở `error_triage.html` kiểm tra bằng mắt từng cụm điểm LiDAR trước khi chốt mã nguyên nhân và bằng chứng.
- **Điều đã học:**
  - Không thể chỉ nhìn một chỉ số gộp (`recall` giảm `3,6` điểm phần trăm từ `83,4%` xuống `79,8%`) rồi quy hết cho nhãn hay mô hình: khi cắt lát mới thấy `86%` số TP mất đi (`210/245`) rơi vào riêng `Class 5`, còn trên mẫu 40 episode lỗi lại phân tán đều giữa mô hình (`MDL = 13`), nhãn (`LBL = 13`) và cảm biến (`SNS = 11`, bên cạnh `PRC = 3`).
  - Phân tích theo **episode** (kèm bằng chứng số như số điểm LiDAR, khoảng cách, trạng thái `v1` và vị trí khoảng đứt) giúp tránh đếm trùng lặp cùng một track lỗi qua nhiều frame và phân tách rạch ròi lỗi thật của mô hình khỏi lỗi nhãn hoặc thiếu điểm LiDAR.

# Changelog guideline v0 → v1

Mỗi dòng trỏ tới một đề xuất (CR) đã được Coach duyệt. Số liệu lấy từ `submission/iaa_v0.md` (clip_086, 3 annotator).

| Rule ID | Thay đổi (thêm / sửa / bỏ) | CR | Lý do (có số liệu) |
|---|---|---|---|
| R-LANE-01 | thêm | CR-Ronaldo-01 | α lane.color v0 = 0,211 [CI 0,123; 0,283]; kappa lane.color hieu–long 0,00, phu–long 0,00; cùng vạch trái được gán yellow (2/3) và white (1/3) do đèn đường ban đêm (EC-01) |
| R-SIGN-01 | thêm | CR-Ronaldo-02 | traffic_sign F1 v0 = 0,00 ở 2/3 cặp; 3/5 track biển của phu là biển tên đường/tên trường, hieu và long không gán biển nào (EC-04, EC-05) |
| R-TRK-02 | sửa | CR-Ronaldo-03 | Cờ occluded trên drivable: long 87/100 track-frame, hieu 0, phu 0; quy tắc v0 không nói phạm vi áp dụng, mâu thuẫn với mục Hình học (EC-06) |

Chưa đổi: EC-07 (road_curb trái bị xe đỗ che) để mở, tiếp tục theo R-TRK-02.

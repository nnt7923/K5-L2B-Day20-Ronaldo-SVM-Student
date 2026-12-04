# Exit ticket và retro · Day 20 · Nhóm Ronaldo

Overlap clip_086 (Hà Nội, ban đêm, 3 annotator) + 6 clip riêng (clip_004, 083, 174, 289, 308, 357). Số liệu từ `iaa_report.md`, `gold_report.md`, `qc2_sheet.csv`.

## Tự chấm (7 điểm)

### nnt7923 (Trường)
1. α lane.color thay đổi rõ nhất: 0,211 (v0) → 1,000 (v1); α lane.style 0,049 → 1,000.
2. Khó nhất: CR-Ronaldo-01 / R-LANE-01 — màu vạch trái clip_086 f0–f49 dưới đèn đường đêm (yellow/yellow/white ở v0); chốt theo chức năng vạch, xe ngược chiều ở f0, f45 → yellow.
3. ✓ Release: mẫu 115 nhãn trên 7/7 clip, 0 lỗi nặng, 0 lỗi chính (0,0% ≤ 5%), 1 lỗi nhẹ, 0 ca chờ duyệt.

### kudo2382k4 (Hiếu)
1. F1 gộp hieu↔phu: 0,57 (v0) → 0,90 (v1); F1 của Hiếu so team-gold 0,96.
2. Khó nhất: R-TRK-03 (kết thúc track) — v0 Hiếu dừng lane R1 và drivable ở f20, road_curb ở f39 trên clip_086 (EC-03); clip_004 f3→f4 drivable đổi ID (QCV-21) phải nối lại.
3. ✓ Release: 115 nhãn kiểm, 0 lỗi nặng, 0/115 lỗi chính = 0,0%, 1 lỗi nhẹ.

### nguyendinhphu2004 (Phú)
1. traffic_sign F1: 0,00 ở 2/3 cặp (v0) → 0,98–1,00 (v1).
2. Khó nhất: CR-Ronaldo-02 / R-SIGN-01 — biển tên đường/tên trường clip_086 f0–f11, f19–f39 (EC-05); clip_174 #3 sửa prohibitory → warning, #4 → information.
3. ✓ Release: 115 nhãn kiểm, 0 lỗi nặng, 0,0% lỗi chính, 0 ca mơ hồ chờ duyệt.

### Long16082004 (Long)
1. α lane.color 0,211 (v0) → 1,000 (v1); kappa lane.color hieu↔long 0,00 → 1,00.
2. Khó nhất: R-LANE-01 (CR-Ronaldo-01) — lane #0/#4 clip_086 (EC-01, EC-02): v0 gán white và L1 solid; v1 sửa thành yellow L1 solid / white R1 dashed theo vị trí vạch.
3. ✓ Release: 115 nhãn kiểm, 0 lỗi nặng, lỗi chính 0/115 = 0,0%.

### hhuuphucc (Phúc)
1. F1 gộp long↔phu 0,78 (v0) → 0,91 (v1); F1 so team-gold 0,94–0,97 (15/15).
2. Khó nhất: EC-07 / R-TRK-02 — mép đường trái clip_086 f0–f45 bị xe đỗ che; team-gold bỏ mép trái, road_curb vẫn lệch TB 7,1–12,8 px.
3. ✓ Release: 115 nhãn kiểm (61 trên team-gold clip_086), 0 lỗi nặng, 0 lỗi chính, 1 lỗi nhẹ (QCV-23 drivable #4 f17).

## Retro nhóm (3 điểm)

1. **Giữ lại:** chốt guideline v0 bằng commit trước Round 1 và chỉ sửa quy tắc qua CR — 3/3 CR được duyệt, F1 gộp tăng 0,57–0,78 → 0,90–0,97.
2. **Mất thời gian nhất:** đối chiếu nhãn theo số ID thay vì vị trí: hướng dẫn sửa Round 2 theo ID làm lần xuất v1 đầu của Long tráo thuộc tính hai vạch (α lane tạm thời −0,488), mất thêm 1 vòng xuất lại; ngoài ra 6 clip riêng chỉ làm sau 21:00 vì chưa có pool.txt đầu buổi.
3. **Lần sau:** Trường lấy pool.txt + session.md ngay đầu buổi và chia clip riêng cùng lúc với overlap; Phúc chạy check_tracks ngay khi mỗi XML được push; đối chiếu bất đồng bằng ảnh chồng nhãn theo vị trí, không theo ID.

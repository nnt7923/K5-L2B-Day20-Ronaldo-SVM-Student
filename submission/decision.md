# Memo quyết định (5 dòng)

Nhóm: Ronaldo · Guideline: v1 · Ngày: 2026-12-04 · Dữ liệu: 7 clip bắt buộc (clip_086 overlap + 6 clip riêng), 350 frame
Mẫu kiểm: 115 nhãn (≥ 60; 61 trên clip_086 team-gold, 9 trên mỗi clip riêng) · lỗi nặng: 0 · lỗi chính: 0/115 = 0,0% · lỗi nhẹ: 1 (QCV-23 drivable #4 clip_086 f17)
Đồng thuận (overlap clip_086, 3 annotator): F1 gộp 0,57–0,78 → 0,90–0,97, kappa lane.color 0,00–1,00 → 1,00, α lane.style 0,049 → 1,000 và α lane.color 0,211 → 1,000 (CI 95% [1,000; 1,000]), ID switch/100 track-frame 0,00 → 0,00; F1 so team-gold 0,94–0,97 (15/15)
Quyết định: ✓ Release — lý do: 0 lỗi nặng, lỗi chính 0,0% ≤ 5%, 0 ca mơ hồ chờ duyệt (3/3 CR đã duyệt); 6 lỗi do check_tracks + kiểm mẫu phát hiện (clip_004: 1 QCV-21 + 1 QCV-24; clip_083: 1 track crosswalk ngoài 5 lớp; clip_357: 1 QCV-22 đèn; clip_174: 2 sai nhóm biển; clip_308: nhóm biển được Long xác nhận đúng) đã sửa và xuất lại trước khi chốt mẫu
Rủi ro còn lại: chỉ 1/7 clip ban đêm và 0/7 clip mưa; road_curb lệch TB 7,1–12,8 px (> 5 px) và EC-07 (mép đường bị xe đỗ che) chưa có CR; 7/7 clip do nhóm tự tải, chưa qua làm mờ của Coach; không có nguồn pre-label (prelabel_report.md)

# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: Ronaldo_clip_086_hieu.xml, Ronaldo_clip_086_long.xml, Ronaldo_clip_086_phu.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### hieu ↔ long

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 42 | 58 | 0 | 0,42 | 1,00 | 0,59 | — | — |
| lane | polyline | 71 | 29 | 0 | 0,71 | 1,00 | 0,83 | 4,7 | 0,58 |
| road_curb | polyline | 40 | 10 | 0 | 0,80 | 1,00 | 0,89 | 6,6 | 0,33 |

F1 gộp (micro): **0,76**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 71 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 71 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 153 track-frame đã khớp → **0,00 / 100 track-frame**

### hieu ↔ phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 42 | 58 | 0 | 0,42 | 1,00 | 0,59 | — | — |
| lane | polyline | 71 | 29 | 0 | 0,71 | 1,00 | 0,83 | 4,6 | 0,59 |
| road_curb | polyline | 34 | 48 | 6 | 0,41 | 0,85 | 0,56 | 10,4 | 0,15 |
| traffic_sign | rectangle | 0 | 80 | 0 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,57**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 71 | 1,00 | tốt (≥ 0,8) |
| lane.color | 71 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 147 track-frame đã khớp → **0,00 / 100 track-frame**

### long ↔ phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 4,2 | 0,68 |
| road_curb | polyline | 40 | 42 | 10 | 0,49 | 0,80 | 0,61 | 12,8 | 0,03 |
| traffic_sign | rectangle | 0 | 80 | 0 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,78**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 100 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 100 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 240 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 3 | 70,7% | 0,049 | [-0,061; 0,142] | không dùng (< 0,667) |
| lane.color | 100 | 3 | 58,7% | 0,211 | [0,123; 0,283] | không dùng (< 0,667) |
| traffic_sign.group | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hieu | 0 | 153 | — |
| long | 0 | 250 | — |
| phu | 0 | 362 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `Ronaldo_clip_086_hieu.xml` · `3ac4ca853b3898bab8b97d148f4244434d5636123ba869b633a3074dade1eed3`
- `Ronaldo_clip_086_long.xml` · `429c98903d19642d39bc17ed020e86f6ff209f63a191382c7bacaec72b4d8a67`
- `Ronaldo_clip_086_phu.xml` · `b8a3b20d5b19286306643a7f2aadf04f3bdbcfb301ce1779cb005f56a09fb4fd`

## IAA v1

- File: Ronaldo_clip_086_hieu.xml, Ronaldo_clip_086_long.xml, Ronaldo_clip_086_phu.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### hieu ↔ long

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 93 | 7 | 7 | 0,93 | 0,93 | 0,93 | 6,1 | 0,44 |
| road_curb | polyline | 48 | 2 | 2 | 0,96 | 0,96 | 0,96 | 7,1 | 0,23 |
| traffic_sign | rectangle | 28 | 1 | 0 | 0,97 | 1,00 | 0,98 | — | — |

F1 gộp (micro): **0,97**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 93 | 1,00 | tốt (≥ 0,8) |
| lane.color | 93 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 28 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 269 track-frame đã khớp → **0,00 / 100 track-frame**

### hieu ↔ phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 99 | 1 | 1 | 0,99 | 0,99 | 0,99 | 5,6 | 0,58 |
| road_curb | polyline | 39 | 43 | 11 | 0,48 | 0,78 | 0,59 | 10,9 | 0,15 |
| traffic_sign | rectangle | 28 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,90**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 99 | 1,00 | tốt (≥ 0,8) |
| lane.color | 99 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 28 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 266 track-frame đã khớp → **0,00 / 100 track-frame**

### long ↔ phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 4,2 | 0,68 |
| road_curb | polyline | 40 | 42 | 10 | 0,49 | 0,80 | 0,61 | 12,8 | 0,03 |
| traffic_sign | rectangle | 28 | 0 | 1 | 1,00 | 0,97 | 0,98 | — | — |

F1 gộp (micro): **0,91**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 100 | 1,00 | tốt (≥ 0,8) |
| lane.color | 100 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 28 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 268 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 100 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 28 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hieu | 0 | 278 | — |
| long | 0 | 279 | — |
| phu | 0 | 310 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `Ronaldo_clip_086_hieu.xml` · `221cae30da0d7190bb0d79ce1eaf223d2958fa3ec5c784b3d8ae31594b694da2`
- `Ronaldo_clip_086_long.xml` · `90bf46455af1d4991f4d13fde4e1c824609cb6fc94cfb79785ee441bd05c1ff4`
- `Ronaldo_clip_086_phu.xml` · `808be84faae764fc91910d42affe591c1618d0591b2f071f5520f6bc533f09ea`

## Phân tích bất đồng

Overlap clip: clip_086 (Hà Nội, ban đêm), 3 annotator (hieu, phu, long), guideline v0 → v1 qua CR-Ronaldo-01..03.

**Tổng quan v0 → v1.** F1 gộp: hieu↔phu 0,57 → 0,90; hieu↔long 0,76 → 0,97; long↔phu 0,78 → 0,91. Krippendorff α lane.style 0,049 → 1,000 và lane.color 0,211 → 1,000. ID switch 0 và flicker 0 ở cả hai vòng.

1. **Màu vạch trái ban đêm — clip_086 lane trái, f0–f49 (EC-01, loại B).** v0: hieu và phu gán yellow, long gán white; α lane.color 0,211. Nguyên nhân: đèn đường vàng làm màu vạch khó đọc và v0 không có tiêu chí. Xử lý: CR-Ronaldo-01 thêm R-LANE-01 (màu theo chức năng vạch; xe ngược chiều bên trái ở f0, f45 → yellow). v1: kappa lane.color 1,00 ở cả 3 cặp, α 1,000. Ghi chú: lần xuất v1 đầu tiên của long đặt nhầm thuộc tính giữa hai track vạch (α tạm thời −0,488); long sửa và xuất lại trước khi phân xử.
2. **Biển tên đường / tên trường — f0–f11, f19–f39, f30–f48 (EC-04, EC-05; loại A + B).** v0: chỉ phu gán 5 traffic_sign (2 biển cấm đỗ, 3 biển chữ nhật tên đường/tên trường); traffic_sign F1 0,00 ở 2/3 cặp. Xử lý: CR-Ronaldo-02 thêm R-SIGN-01 (chỉ biển QCVN 41); hieu và long bổ sung 2 biển cấm đỗ f14–f17, f26–f49. v1: traffic_sign F1 0,98–1,00, cả 3 người cùng 2 biển prohibitory.
3. **Mép đường trái bị xe đỗ che — f0–f45 (EC-07, loại B, chưa xử lý).** phu gán 2 road_curb (mép trái occluded 20/46 frame), hieu và long chỉ gán mép phải. v1 road_curb F1: hieu↔long 0,96 nhưng hieu↔phu 0,59, long↔phu 0,61; độ lệch TB 7,1–12,8 px (> 5 px). Chưa gửi CR nên v1 giữ quy tắc R-TRK-02; đây là rủi ro còn lại, đề xuất CR ở vòng sau: quy định khi nào gán mép đường bị che liên tục.

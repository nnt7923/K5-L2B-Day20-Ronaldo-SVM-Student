# Báo cáo đồng thuận (IAA)

- File: Ronaldo_clip_086_hieu.xml, Ronaldo_clip_086_phu.xml, Ronaldo_clip_086_long.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## hieu ↔ phu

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

## hieu ↔ long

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

## phu ↔ long

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 4,2 | 0,68 |
| road_curb | polyline | 40 | 10 | 42 | 0,80 | 0,49 | 0,61 | 12,8 | 0,03 |
| traffic_sign | rectangle | 0 | 0 | 80 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,78**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 100 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 100 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 240 track-frame đã khớp → **0,00 / 100 track-frame**

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 3 | 70,7% | 0,049 | [-0,061; 0,142] | không dùng (< 0,667) |
| lane.color | 100 | 3 | 58,7% | 0,211 | [0,123; 0,283] | không dùng (< 0,667) |
| traffic_sign.group | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hieu | 0 | 153 | — |
| phu | 0 | 362 | — |
| long | 0 | 250 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

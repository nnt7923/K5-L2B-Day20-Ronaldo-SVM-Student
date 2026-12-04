# Guideline v0 · Nhóm Ronaldo · Road v2.0 · Ngày 2026-12-04

> Tối đa một trang. Xuất PDF khi nộp (guideline_v0.pdf). Chỉ gán phần tử đường, không gán xe, người.
> Dữ liệu: clip_086 (overlap) — Hà Nội ban đêm, đường đô thị nhiều làn, 50 frame, 5 fps, 1280×720.

## 1. Lớp cốt lõi (5 lớp) và lý do

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn |
|---|---|---|---|
| lane | polyline (track) | position, style, color, kind | Phần tử chính của clip_086 theo metadata; style và color là 2/4 thuộc tính đo kappa |
| road_curb | polyline (track) | — | Mép đường thấy ở hai bên trong 5/5 frame mẫu (f0, f10, f20, f30, f40) |
| drivable | polygon (track) | area_type | Vạch mờ ban đêm, cần vùng chạy được để mô tả làn khi vạch không đọc được |
| traffic_light | rectangle (track) | color (đổi theo thời gian), type | Gán nếu xuất hiện; giữ để dùng chung guideline với clip riêng có đèn |
| traffic_sign | rectangle (track) | group | Gán nếu xuất hiện; clip_086 có nhiều biển hiệu cửa hàng dễ gán nhầm |

## 2. Năm quy tắc quan trọng nhất cho video

1. **[R-TRK-01] ID ổn định:** Khi cùng một vạch, mép đường, đèn hoặc biển còn trong hình, thì phải giữ **một track ID** suốt clip; vạch đứt nét là **một polyline nối qua các khoảng trống**, không tách mỗi đoạn sơn thành một track. Đạt: 0 ID switch trên phần tử không bị che.
2. **[R-TRK-02] Khi bị che:** Khi phần tử bị xe/người che **≤ 5 frame liên tiếp (1 s)** rồi hiện lại lệch ≤ 20 px so với vị trí nội suy, thì giữ ID cũ và bật cờ **occluded** ở các frame bị che (che > 50% chiều dài/diện tích). Che > 5 frame hoặc không chắc là cùng vật → mở track mới và ghi `edge_cases.csv`.
3. **[R-TRK-03] Kết thúc track:** Khi phần tử ra khỏi khung hình hoặc không còn nhìn thấy > 5 frame, thì đặt **outside** tại frame đầu tiên không còn thấy; không kéo dài track bằng nội suy qua frame không thấy.
4. **[R-TRK-04] Bắt đầu track:** Khi phần tử mới xuất hiện và nhìn rõ (vạch dài ≥ 2 đoạn sơn, biển/đèn rộng ≥ 15 px), thì mở track tại frame đầu tiên thấy rõ. Khi vạch đổi kiểu (liền ↔ đứt) hoặc đổi màu, thì kết thúc track cũ và mở track mới, vì style/color của lane không đổi trong một track.
5. **[R-LIGHT-01] Thuộc tính theo thời gian:** Khi đèn đổi màu thật, thì đổi `color` **đúng tại frame đầu tiên thấy màu mới** và giữ nguyên đến lần đổi thật tiếp theo. Đạt: 0 flicker (không có đổi màu kéo dài < 3 frame).

Hình học: polyline lane/road_curb đi theo **tâm vạch sơn / chân mép đường**, bắt đầu ở mép dưới ảnh (hoặc điểm thấp nhất nhìn thấy) và dừng ở điểm xa nhất còn phân biệt được; lệch ≤ 5 px so với vạch (quy ước Day 11). `position`: L1/R1 = vạch ngay bên trái/phải làn xe quay, L2/R2 = vạch kế tiếp. `drivable`: phần làn xe quay = `direct`, làn bên cạnh cùng chiều = `alternative`; không khoét lỗ quanh xe máy, vùng bị xe che vẫn tính là drivable.

## 3. Vùng và đối tượng không gán

- Biển hiệu, bảng đèn, chữ của cửa hàng (vd. biển nhà thuốc, shop thời trang) — **không phải** traffic_sign.
- Phản chiếu đèn trên mặt đường ướt/bóng; vệt sáng đèn pha.
- Xe, người, biển số, mặt người (đã có quy định chung).
- Phần trời và nhà cao tầng phía trên đường chân trời.

## 4. Ca chưa rõ (để ngỏ, ghi vào edge_cases.csv)

- Vạch quá mờ hoặc bị lóa đèn: chỉ thấy rõ một phần — gán phần thấy rõ hay bỏ cả vạch? (R-AMB)
- Xe máy che kín vạch > 5 frame nhưng chắc chắn là cùng vạch: giữ ID hay mở mới?
- Điểm xa nhất của polyline ban đêm: dừng ở đâu khi vạch mờ dần?
- Mép đường bị xe đỗ, vỉa hè lấn chiếm che liên tục: vẽ theo mép thật hay mép nhìn thấy?
- Ranh giới `direct`/`alternative` khi không có vạch rõ.

# Báo cáo pre-label · Nhóm Ronaldo

- Nguồn pre-label: **không có**. Metadata Coach ghi clip_086 có "1 track gợi ý từ nhãn mồi theo khung hình thực", nhưng nhóm không nhận được file XML pre-label và lớp không chỉ định model/instance CVAT có model ánh xạ Road v2.0.
- ID track đã review: 0 · accept: 0 · edit: 0 · delete: 0 · missed: — (không đo được).
- Thư mục `prelabel/` để trống vì không có XML gốc.
- Hệ quả: cả 7 clip được gán thủ công từ đầu bằng Track mode + keyframe/nội suy trong CVAT. Thời gian gán Round 1 clip_086 theo mốc tạo/cập nhật trong XML v0: hieu 25 phút, phu 25 phút, long 76 phút.
- Nếu có nguồn pre-label ở lần sau: chạy `svmlab.prelabel_acceptance` trên 1 clip riêng (đề xuất clip_289 vì có traffic_light) và so tỉ lệ accept/edit/delete với số track gán tay.

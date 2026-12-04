# So với team-gold và quyết định

Team-gold: `Ronaldo_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| Ronaldo_clip_086_hieu | 0,96 | 15,0 | 0 | 0,00 |
| Ronaldo_clip_086_long | 0,97 | 15,0 | 0 | 0,00 |
| Ronaldo_clip_086_phu | 0,94 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| Ronaldo_clip_086_hieu | drivable | 100 | 0 | 0 | 1,00 |
| Ronaldo_clip_086_hieu | lane | 99 | 1 | 1 | 0,99 |
| Ronaldo_clip_086_hieu | road_curb | 39 | 11 | 7 | 0,81 |
| Ronaldo_clip_086_hieu | traffic_sign | 28 | 0 | 0 | 1,00 |
| Ronaldo_clip_086_long | drivable | 100 | 0 | 0 | 1,00 |
| Ronaldo_clip_086_long | lane | 100 | 0 | 0 | 1,00 |
| Ronaldo_clip_086_long | road_curb | 40 | 10 | 6 | 0,83 |
| Ronaldo_clip_086_long | traffic_sign | 28 | 1 | 0 | 0,98 |
| Ronaldo_clip_086_phu | drivable | 100 | 0 | 0 | 1,00 |
| Ronaldo_clip_086_phu | lane | 100 | 0 | 0 | 1,00 |
| Ronaldo_clip_086_phu | road_curb | 46 | 36 | 0 | 0,72 |
| Ronaldo_clip_086_phu | traffic_sign | 28 | 0 | 0 | 1,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| Ronaldo_clip_086_hieu | lane.style | 99 | 1,00 |
| Ronaldo_clip_086_hieu | lane.color | 99 | 1,00 |
| Ronaldo_clip_086_hieu | traffic_sign.group | 28 | — |
| Ronaldo_clip_086_long | lane.style | 100 | 1,00 |
| Ronaldo_clip_086_long | lane.color | 100 | 1,00 |
| Ronaldo_clip_086_long | traffic_sign.group | 28 | — |
| Ronaldo_clip_086_phu | lane.style | 100 | 1,00 |
| Ronaldo_clip_086_phu | lane.color | 100 | 1,00 |
| Ronaldo_clip_086_phu | traffic_sign.group | 28 | — |

## Phiếu QC 2

Mẫu kiểm: 115 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 0 (0,0%) · lỗi nhẹ: 1 · ca mơ hồ chờ duyệt: 0

**Quyết định: ✓ Release** — lý do: 0 lỗi nặng, lỗi chính 0,0% ≤ 5%, không còn ca mơ hồ chờ.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 61 | 274 | Đã lấy mẫu |
| clip_004 | 9 | 277 | Đã lấy mẫu |
| clip_083 | 9 | 257 | Đã lấy mẫu |
| clip_174 | 9 | 177 | Đã lấy mẫu |
| clip_289 | 9 | 200 | Đã lấy mẫu |
| clip_308 | 9 | 312 | Đã lấy mẫu |
| clip_357 | 9 | 408 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `Ronaldo_clip_004_hieu.xml` · `2e7458f86fd30188a42e0d9daab4b1e29fd6e5f53ef0808592df068a9f0fb29c`
- `Ronaldo_clip_083_hieu.xml` · `0cb94b678d4479f6006444c0baa51090c1bb786383e281ce674fe18490aa63ae`
- `Ronaldo_clip_086_hieu.xml` · `43dc5466376d190a3c609e292387dbbdfa70ac9086c2a7e35f0e9e3b15450e56`
- `Ronaldo_clip_086_long.xml` · `e9cc9ae2c028444ed8e3cf0d78e658d659f27d0fca80d1419be2cd7a94d32688`
- `Ronaldo_clip_086_phu.xml` · `1a90512e9ef33abf0cd53e2e9f464870793c8ec7ead01965acb791d382888f6f`
- `Ronaldo_clip_086_team-gold.xml` · `4665e315dd02020460fc03c802fac111a43a9eed118047bdcb100bda004859af`
- `Ronaldo_clip_174_phu.xml` · `2da0bea47a3448ec744a357f28c120c8464f0bd2826afb41c53f568b823fc4de`
- `Ronaldo_clip_289_phu.xml` · `d3605798f9edf44ef5d5f4194206ccbcfc5b540c80b99d59d998d4566a86f89d`
- `Ronaldo_clip_308_long.xml` · `21844889f407d541defa517cdc50764ec99b8beb9c504e86e13b3b7dcbd0f45e`
- `Ronaldo_clip_357_long.xml` · `1f7085b461a7abe9fe3404a715a8d91960233d62f63fdc78a429d438e68361da`
- `qc2_sheet.csv` · `00ef9a16317f2c1640703a782b9182687a652cfd52f663c1a0741509463a4d4e`

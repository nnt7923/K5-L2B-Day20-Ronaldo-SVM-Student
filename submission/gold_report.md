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

## Tệp đầu vào (SHA-256)

- `Ronaldo_clip_086_hieu.xml` · `43dc5466376d190a3c609e292387dbbdfa70ac9086c2a7e35f0e9e3b15450e56`
- `Ronaldo_clip_086_long.xml` · `e9cc9ae2c028444ed8e3cf0d78e658d659f27d0fca80d1419be2cd7a94d32688`
- `Ronaldo_clip_086_phu.xml` · `1a90512e9ef33abf0cd53e2e9f464870793c8ec7ead01965acb791d382888f6f`
- `Ronaldo_clip_086_team-gold.xml` · `4665e315dd02020460fc03c802fac111a43a9eed118047bdcb100bda004859af`

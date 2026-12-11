# Pre-label có tiết kiệm công không · Nhóm T006

Frame Day 24 đã đo: `s01f02` · bản CSV sau khi sửa: `local/t1_final.csv` (từ `r1_L1_T.csv` Day 24) · bản chuẩn Day 24 v1: `local/day24_v1.csv` (từ `r2_L1_K2.csv`) · lệnh: `python scripts/prelabel.py cost local/t1_pre.csv local/day24_v1.csv --frame s01f02`

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa | 19 | 0 | 9 | 4 | 6,7 |
| pre-label → Day 24 v1 | 17 | 2 | 9 | 4 | 7,7 |
| bản bạn sửa → Day 24 v1 | 21 | 2 | 0 | 0 | 1,0 |

Vẽ mới toàn bộ 23 box trong bán kính 50 m tốn `1 × 23 = 23,0` công. Sửa từ pre-label PointPillars tốn `6,7` công ở vòng đầu (tiết kiệm **70,9%**) và `7,7` công tới bản nghiệm thu Day 24 v1 (tiết kiệm **66,5%**). Khoảng cách `1,0` công giữa vòng sửa đầu và Day 24 v1 đến từ đúng 2 box `Car` (`15011` và `15014`) cần chỉnh lại cao độ `z` sau vòng kiểm `checks.py`.

Một lỗi `checks.py` bắt được: lỗi đáy box lệch mặt đất `E2` (`R_DAY`) trên 2 box `15011` (`p9`) và `15014` (`p12`) của `s01f02` (cùng box rỗng `0` điểm `E6` ở `p27`). · Một lỗi nó bỏ sót: 4 vật thể thật mà PointPillars không vẽ box (`E5`), gồm 1 xe `Bus` dài 13,6 m ở `(-31,6; 10,8)`, 1 `Cyclist` ở `(-10,2; 8,6)` và 2 `Pedestrian` ở `(33,8; -5,3)` và `(32,6; -5,5)`, vì script chỉ kiểm được trên box đã tồn tại.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| `s01f02` | `p1` | Car | 0,97 | Rất gần (`6,2 m`), chứa `1.800` điểm LiDAR, kích thước `4,38 × 1,72 × 1,40 m` khớp Bảng 4.3, giữ nguyên từ pre-label tới Day 24 v1 |
| `s01f02` | `p4` | Car | 0,90 | Gần (`8,9 m`), `1.534` điểm LiDAR, kích thước `4,60 × 1,79 × 1,44 m`, hướng và đáy sát mặt đường, không phải chỉnh sửa |
| `s01f02` | `p5` | Car | 0,88 | Khoảng cách `14,7 m`, `556` điểm LiDAR, kích thước `4,28 × 1,88 × 1,42 m` nằm gọn trong Bảng 4.3, khớp hoàn toàn bản v1 |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| `s01f02` | `p27` | Car | 0,20 | Có đúng `0` điểm LiDAR bên trong (`npts=0`), là box ma hoàn toàn, bị xóa ngay khi kiểm |
| `s01f02` | `p28` | Car | 0,20 | Tâm `z = +0,03 m` bay hẳn lên trên mặt đường (`base = -0,78 m`), góc yaw bất thường, là nhiễu false positive và đã bị xóa |
| `s01f02` | `p26` | Car | 0,20 | Xa `37,5 m`, chỉ có `15` điểm LiDAR, chiều dài `3,71 m` nhỏ hơn biên dưới Bảng 4.3, điểm tin cậy rất thấp và đã bị xóa |

Tôi tin model ở lớp `Car` trong phạm vi gần `< 20 m` khi `pp_score ≥ 0,80` và có nhiều điểm LiDAR (`> 200` điểm), vì `17/19` box tin cậy cao trong `s01f02` được giữ nguyên tới bản v1. Ngược lại, tôi không tin model ở ngưỡng `pp_score < 0,45` (toàn bộ 9 box bị xóa đều nằm ở nhóm điểm thấp/xa) và ở các lớp ít gặp hoặc nhỏ (`Bus`, `Cyclist`, `Pedestrian`) do model dễ bỏ sót `E5` (4/4 box phải vẽ thêm trong `s01f02` đều thuộc 3 lớp này).

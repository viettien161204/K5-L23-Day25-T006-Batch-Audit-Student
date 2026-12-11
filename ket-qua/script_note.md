# Ghi chú script · Nhóm T006

## 1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào

Script `src/batch_checks.py` giữ 3 quy tắc từng box (`rule_base` → `E2`, `rule_size` → `E3`, `rule_points` → `E6`) và bổ sung 5 quy tắc cả lô (`batch_rule_*`), chỉ kích hoạt trên class có đủ mẫu (`n ≥ 12` trong bán kính 50 m):

- **`batch_rule_base` (`L-Z`):** Đo trung vị đáy box (`z − h/2`), trung vị độ lệch so với mặt đất cục bộ `median(base − ctx.ground_z)` và tỉ lệ `E2`. Cảnh báo khi `|median(base − ground_z)| > 0,35 m` và `E2 > 60%` (dự phòng `|median_base − REF_BASE| > 0,35 m` nếu thiếu điểm mặt đất).
  - **Bắt được `lo6: L-Z`:** Car `base = -1,23 m`, `base − ground_z = +0,518 m`, `E2 = 71,1%` (`n=128`); Cyclist `base = -0,89 m`, `base − ground_z = +0,555 m`, `E2 = 67,8%` (`n=59`); Pedestrian `base − ground_z = +0,873 m`, `E2 = 80%` (`n=5`).
- **`batch_rule_size` (`L-SIZE`):** Đo trung vị `(l, w, h)`, tỉ lệ nằm trong Bảng 4.3 và tỉ lệ `E3`. Cảnh báo khi `in_table43 < 35%` và `E3 ≥ 30%`.
  - **Bắt được `lo4: L-SIZE`:** Car (`n=135`) có trung vị `(3,54 × 1,49 × 1,27 m)`, `0%` nằm trong Bảng 4.3, `E3 = 35,6%` (nhỏ hơn khoảng `0,85–0,87×` so với trung vị Car các lô còn lại `~4,05 × 1,73 × 1,50 m`). Cyclist và Pedestrian của `lo4` bình thường (`96,7%` và `60%` trong Bảng 4.3).
- **`batch_rule_xy` (`L-XY`):** Đo trung vị lệch ngang `(box − median(ctx.points_in))` trên các box có `≥ 10` điểm LiDAR; khi `hypot(med_dx, med_dy) > 0,25 m`, kiểm chứng thêm bằng bước dịch ngược `(-1,5·med_dx, -1,5·med_dy)` và chỉ cảnh báo khi tổng số điểm LiDAR trong box tăng `> 30%` (loại nhiễu phản xạ 1 mặt trên Car).
  - **Bắt được `lo1: L-XY`:** Cyclist (`n=69`) có `median_dx_dy = (+0,212, -0,239 m)` (`offset = 0,319 m`), dịch ngược `(-0,318, +0,358 m)` làm tổng điểm trong box tăng **`+72,2%`** (kiểm thêm trên Car cũng tăng mạnh khi dịch theo cùng vector `(-0,35, +0,35 m)`).
- **`batch_rule_yaw` (`L-YAW`):** So sánh yaw của `Cyclist` với `Car` gần nhất trong bán kính `8 m` (`ctx.neighbors`), tính tỉ lệ ngược hướng `> 135°` trên tổng số cặp (`rev_rate_all`) và trên các cặp song song (`< 45°` hoặc `> 135°`, loại các cặp giao cắt vuông góc `45–135°`). Cảnh báo khi `n_parallel ≥ 5`, `rev_rate_parallel > 55%` và `rev_rate_all ≥ 35%`.
  - **Bắt được `lo3: L-YAW`:** `17` cặp `Cyclist–Car ≤ 8 m`, trong đó `10` cặp song song thì **`7/10` (`70%`)** ngược hướng `> 135°` (`rev_rate_all = 41,2%`, cao nhất trong 6 lô). Cần xác nhận bằng ảnh camera trong CVAT ở T4.
- **`batch_rule_e_rates` (`L-OTHER`):** Tổng hợp tỉ lệ `E2/E3/E6` cho các class lớn (`n ≥ 12`), cảnh báo nếu tỉ lệ box rỗng/ma `E6 > 45%`. Cả 6 lô đều có `E6 ≤ 9%` trên Car/Cyclist nên không kích hoạt.
- Hai lô còn lại (`lo2`, `lo5`) ra `L-NONE`.

## 2. Cảnh báo nhầm đã thấy (batch nào, vì sao)

- **Cảnh báo nhầm ở `batch_rule_base` bản starter (`lo1`, `lo3`, `lo4` bị báo nhầm `L-Z`):** Bản starter chỉ so `median_base` với hằng số `REF_BASE` với ngưỡng `0,25 m` và `n ≥ 5`, không trừ độ dốc/cao độ mặt đất cục bộ (`ctx.ground_z`):
  - `lo1` (`Cyclist base = -1,18 m`, `Pedestrian = -1,14 m`) và `lo4` (`Cyclist = -1,14 m`) có nhiều xe máy/xe đạp đỗ sát vỉa hè cao hơn mặt đường nên `ctx.ground_z` (phân vị 5% trong vòng 4 m) lấy nhầm cao độ lòng đường thấp hơn; ngay cả sau khi sửa `L-XY` ở `lo1`, `Cyclist` vẫn có `base − ground_z = +0,314 m` (`E2 = 55,1%`) trong khi `base − p5(points_in_z) = -0,188 m` hoàn toàn tương đương các lô sạch (`lo3`: `-0,199 m`, `lo5`: `-0,183 m`). Nâng ngưỡng `L-Z` lên `> 0,35 m` và `E2 > 60%` loại được cảnh báo nhầm này mà vẫn bắt chắc `lo6` (`> 0,51 m`, `E2 ~ 70%`).
  - `lo3` bị báo nhầm chỉ vì `Pedestrian` có đúng `n = 7` box (`base = -1,73 m` vs `REF_BASE = -1,46 m`), trong khi `base − ground_z = +0,005 m` hoàn toàn sát mặt đất.
- **Nguy cơ báo nhầm ở `lo5` (`Pedestrian`, `n = 10`):** Có `median(base − ground_z) = +0,494 m`, `E2 = 70%`, `in_table43 = 20%`, nhưng kiểm từng box thấy độ lệch phân tán mạnh từ `-0,45 m` đến `+1,06 m` (do mẫu nhỏ và vỉa hè/phát hiện xa), còn `Car` (`n=123`) và `Cyclist` (`n=49`) đều bình thường. Đặt `n ≥ 12` giúp tránh báo nhầm `lo5`.
- **Nguy cơ báo nhầm `L-XY` trên `Car` ở `lo2` và `lo6`:** Do LiDAR chỉ quét mặt gần của xe dài ~4,4 m, tâm điểm `points_in` tự nhiên lệch về phía xe thu dữ liệu (`lo2 Car` có `median_dx_dy = (+0,554, +0,070 m)`). Nếu chỉ lấy ngưỡng `hypot(dx, dy) > 0,30 m` sẽ báo nhầm `lo2` và `lo6` thành `L-XY`; bổ sung bước kiểm tra `shift_pts_gain > 30%` đã loại hoàn toàn cảnh báo nhầm này.
- **Nguy cơ báo nhầm `L-SIZE` ở `lo2` (`Cyclist`, `n = 30`):** Có `in_table43 = 53,3%` và `E3 = 26,7%` do nhiều xe máy/xe đạp thấp có `h ≈ 1,1–1,4 m` sát biên dưới Bảng 4.3 (`1,4 m`), không phải co giãn đồng loạt như `lo4 Car` (`0%` trong Bảng 4.3).

## 3. Thứ script không bắt được và cách nhóm bù bằng cách mở box

- **Đầu–đuôi chính xác (`L-YAW` trên `Car`, hoặc `L-YAW` trên `Cyclist` khi không có `Car` gần ≤ 8 m):** Point cloud LiDAR đối xứng gần như 180° nên PCA chỉ kiểm được trục dọc chứ không phân biệt đầu–đuôi; ngoài ra `lo1` và `lo6` cũng có `rev_rate_parallel` quanh `45–48%` dễ gây nhiễu ở ngã tư. **Cách bù:** Ở T4 mở ảnh camera trên CVAT cho ít nhất 2–3 `Cyclist` ở `lo3` (xác nhận `L-YAW`), và mở kiểm tra chéo 2 box (`1 Car + 1 Cyclist`) có ảnh camera rõ ở mỗi lô `L-NONE` (`lo2`, `lo5`) cùng `lo1`/`lo6`.
- **Sai class (`E4`), thiếu box (`E5`), đánh dấu bị che sai (`E8`), và phân biệt box ma (`E6`) vs vật thật ở xa/bị che:** Script chỉ đếm số điểm `< 5` nên không thấy vật bị model bỏ sót (`E5`) hoặc gán nhầm `Truck`/`Car`, `Cyclist`/`Pedestrian`. **Cách bù:** Khi mở box trong Vòng 2–3 ở T4 và khi QC 60 box ở T6, người soi quét nhanh cả ảnh camera và vùng xung quanh để ghi nhận `E4/E5/E6/E8` vào `audit_log.csv` và lập phiếu lỗi ở T5.
- **Tham số sửa chính xác tối ưu (`dx, dy, dz, scale, dyaw`) và phạm vi ảnh hưởng (toàn lô hay 1 class):** Script đưa ước lượng ban đầu; ở T4 nhóm cần đối chiếu thêm giữa các class (ví dụ `lo1` lệch XY ở cả `Car`, `Cyclist`, `Pedestrian`; `lo4` chỉ co `Car`; `lo6` nâng Z cả lô) rồi mở lại ≥ 2 box khác sau khi sửa để xác minh thực tế trên CVAT.

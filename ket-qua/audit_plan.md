# Kế hoạch kiểm định · Nhóm T006

Dữ liệu thống kê trước khi kiểm định (từ `check_setup.py --data data --counts`, mỗi lô 6 frame):
- `lo1` (220 box): Car 142, Cyclist 69, Pedestrian 9
- `lo2` (145 box): Bus 4, Car 82, Cyclist 34, Pedestrian 14, Truck 11
- `lo3` (183 box): Car 138, Cyclist 38, Pedestrian 7
- `lo4` (170 box): Car 135, Cyclist 30, Pedestrian 5
- `lo5` (182 box): Car 123, Cyclist 49, Pedestrian 10
- `lo6` (192 box): Car 128, Cyclist 59, Pedestrian 5

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- **H1 (Lỗi độ cao `L-Z`):** Có ít nhất 1 lô bị lệch độ cao đồng loạt trên class chủ lực (`Car` hoặc `Cyclist`, `n ≥ 10`), biểu hiện qua trung vị độ lệch đáy box so với mặt đất quanh box (`median(base - ground_z)`) hoặc so với đáy tham chiếu `REF_BASE` vượt `0,25 m` kèm tỉ lệ cờ `E2 > 35%`. **Bác bỏ nếu** cả 6 lô đều có `|median(base - ground_z)| ≤ 0,25 m`, `|median_base - REF_BASE| ≤ 0,25 m` và tỉ lệ `E2 ≤ 20%` trên mọi class có `n ≥ 10`.
- **H2 (Lỗi kích thước `L-SIZE`):** Có ít nhất 1 lô bị sai/co giãn kích thước đồng loạt (dài, rộng hoặc cao) trên class `Car` hoặc `Cyclist` (`n ≥ 10`), khiến tỉ lệ box nằm trong Bảng 4.3 xuống dưới `60%` (hoặc tỉ lệ cờ `E3 > 35%`), hoặc trung vị `l/w/h` lệch `> 12%` so với trung vị các lô còn lại. **Bác bỏ nếu** mọi lô đều có ≥ 75% box trong Bảng 4.3, `E3 ≤ 20%` và trung vị `l/w/h` chênh lệch `≤ 10%` giữa các lô.
- **H3 (Lỗi lệch vị trí ngang `L-XY`):** Có ít nhất 1 lô bị dịch vị trí trên mặt phẳng `(x, y)` đồng loạt so với cụm điểm LiDAR bên trong/quanh box (`ctx.points_in`), làm độ lệch trung vị giữa tâm box và tâm cụm điểm LiDAR `hypot(med_dx, med_dy) > 0,35 m` (hoặc lệch nhất quán cùng hướng `> 0,25 m`) trên các box có đủ điểm (`≥ 20` điểm), đồng thời tỉ lệ cờ `E6` (ít điểm trong box) tăng bất thường so với các lô khác. **Bác bỏ nếu** mọi lô đều có `hypot(med_dx, med_dy) ≤ 0,25 m` trên `Car`/`Cyclist` và phân bố `E6` tương đồng giữa 6 lô.
- **H4 (Lỗi ngược hướng `L-YAW`):** Có ít nhất 1 lô bị đảo/lệch hướng yaw đồng loạt trên `Cyclist` (hoặc `Car`), làm tỉ lệ `Cyclist` quay ngược (`Δyaw > 135°`) so với `Car` gần nhất trong bán kính `8 m` (`ctx.neighbors`) vượt `50%` (khi có ≥ 5 cặp lân cận) và xác nhận được trên ảnh camera. **Bác bỏ nếu** mọi lô có tỉ lệ ngược hướng `≤ 30%` và khi mở ≥ 2 box đối chiếu ảnh camera ở mỗi lô nghi ngờ thì đầu xe/xe đạp đều đúng hướng.
- **H5 (Nhiễu mẫu nhỏ & lỗi lẻ của model):** Ở `lo2` (lô duy nhất có `Bus` n=4 và `Truck` n=11) và class `Pedestrian` (n=5–14 ở cả 6 lô), các cảnh báo xuất hiện trên class mẫu nhỏ (`n < 10`) hoặc lỗi lặp giống nhau trên nhiều lô (ví dụ thiếu box / box ma ở xa > 30 m) là đặc trưng của model hoặc nhiễu mẫu chứ không phải lỗi cả lô. **Bác bỏ nếu** kiểm chứng trực tiếp trên CVAT (≥ 3 box) cho thấy một lỗi hình học lặp nhất quán trên ≥ 60% số box của class đó và chỉ xuất hiện riêng ở một lô.

## 2. Thống kê sẽ tính (script `src/batch_checks.py`)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box `z − h/2` và trung vị lệch mặt đất `base − ground_z` | Car, Truck, Bus, Cyclist, Pedestrian (`n ≥ 5`) | `REF_BASE` trong README và `ctx.ground_z` quanh box | `|median(base − ground_z)| > 0,25 m` hoặc `|median_base − REF_BASE| > 0,25 m` kèm `E2 > 35%` → `L-Z` |
| Trung vị `l, w, h`, tỉ lệ nằm trong Bảng 4.3, tỉ lệ cờ `E3` | Car, Truck, Bus, Cyclist, Pedestrian (`n ≥ 5`) | Bảng 4.3 trong README và trung vị các lô khác | Trong Bảng 4.3 `< 60%` hoặc `E3 > 35%` (ưu tiên kiểm `n ≥ 10`, đối chiếu chéo với các lô khác) → `L-SIZE` |
| Trung vị độ lệch tâm box so với tâm cụm điểm LiDAR `(dx, dy)` và độ phân tán; tỉ lệ `E6` | Car, Truck, Bus, Cyclist (`n ≥ 10`, box có `≥ 20` điểm) | Cụm điểm `ctx.points_in(box)` (và vùng mở rộng quanh box) cùng các lô khác | `hypot(med_dx, med_dy) > 0,30 m` (và độ lệch nổi bật so với 5 lô còn lại) → `L-XY` |
| Tỉ lệ `Cyclist` ngược hướng (`Δyaw > 135°`) so với `Car` gần nhất trong bán kính 8 m | Cyclist (`≥ 5` cặp có Car trong 8 m) | `ctx.neighbors(box, 8.0)` và xác nhận bằng ảnh camera | Tỉ lệ ngược hướng `> 50%` → `L-YAW` (cần mở ≥ 2 ảnh camera xác nhận) |
| Tỉ lệ box bị cảnh báo theo từng mã `E2`, `E3`, `E6` | Tất cả class × từng lô | So sánh mặt bằng chung 6 lô | Tỉ lệ mã E vượt `> 35%` trên class `n ≥ 10` và cao hơn rõ rệt các lô còn lại → đánh dấu kiểm tra ưu tiên |

## 3. Ngân sách 40 lần mở box

Nhóm 5 người (`P1`–`P5`), xoay vòng 3 vòng ở T4 theo `TEAM.md`. T1 dùng frame Day 24 (không đụng 6 lô hôm nay nên `T1 đã mở = 0`).

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 3 | 2 | 2 | 7 |
| lo2 | 0 | 4 | 2 | 2 | 8 |
| lo3 | 0 | 3 | 2 | 1 | 6 |
| lo4 | 0 | 3 | 2 | 1 | 6 |
| lo5 | 0 | 3 | 2 | 1 | 6 |
| lo6 | 0 | 3 | 2 | 2 | 7 |
| **Cộng** | **0** | **19** | **12** | **9** | **40** |

*Ghi chú phân bổ:* `lo2` được cấp thêm 1 lượt ở Vòng 2 vì là lô duy nhất có đủ 5 class (gồm thêm `Truck`, `Bus`); `lo1` và `lo6` có nhiều box nhất (220 và 192 box) nên được giữ thêm 1 lượt dự phòng. Phần **Dự phòng (9 lượt)** có thể điều chuyển linh hoạt sang lô phát hiện cảnh báo phức tạp (như xác minh `L-YAW` trên nhiều camera hoặc thử nghiệm hoàn tác sửa).

**Cách rút box:**
- **Lô bị script cảnh báo:** Vòng 2 mở tối đa 3 box có độ lệch/cờ nặng nhất rải trên ≥ 2 frame khác nhau (xem cả góc nhìn bên, BEV và ảnh camera). Sau khi sửa cả lô bằng `fix_lot.py`, Vòng 3 mở ít nhất **2 box khác** (chưa mở ở Vòng 2) để xác minh độc lập.
- **Lô script không cảnh báo (`L-NONE`):** Vòng 2 mở 2 box đại diện (chọn theo seed cố định `T006`, gồm 1 `Car` + 1 `Cyclist` gần `< 30 m` có ảnh camera rõ) để phát hiện lỗi mà script dễ sót (đặc biệt là `L-YAW` trên `Car` hoặc lỗi lẻ nghiêm trọng); chỉ dùng thêm lượt dự phòng nếu phát hiện dấu hiệu lặp.

## 4. Khi nào dừng, khi nào kết luận

- **Script cảnh báo một batch:** mở tối đa **3 box**, xem đồng thời góc nhìn trên (BEV), góc nhìn bên (kiểm tra đáy box chạm mặt đất `z`) và 7 ảnh camera (kiểm tra đầu xe/hướng `yaw`, class) để xác nhận trước khi chạy `fix_lot.py` sửa cả batch. Nếu cả 3 box đều cùng 1 hướng lệch khớp với tham số script đo được thì dừng mở và tiến hành sửa ngay.
- **Coi batch không có lỗi hàng loạt (`L-NONE`) khi:** mọi chỉ số ở Mục 2 đều nằm trong ngưỡng bình thường, không lệch rõ so với mặt bằng chung 6 lô, và 2 box mở kiểm chứng ở Vòng 2 không thể hiện lỗi hình học lặp trên cùng class (vẫn ghi các lỗi lẻ nếu gặp vào phiếu lỗi T5).
- **Kết luận là lỗi hàng loạt (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`, `L-OTHER`) khi:** (1) script phát hiện độ lệch hệ thống rõ rệt trên một class đủ lớn (`n ≥ 10`, hoặc có dấu hiệu rất rõ trên class riêng biệt) nổi bật so với các lô còn lại, **và** (2) kiểm chứng trực tiếp trên CVAT (≥ 2–3 box) xác nhận cùng một kiểu lệch lặp lại với cùng chiều/hướng lệch.
- **Dừng sửa & hoàn tác khi:** sau khi chạy `fix_lot.py` và chạy lại `batch_checks.py --fixed ket-qua`, chỉ số cảnh báo không giảm hoặc làm tăng cờ lỗi ở class khác, hoặc Vòng 3 xác minh trên ≥ 2 box khác thấy box tệ hơn bản gốc.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

-

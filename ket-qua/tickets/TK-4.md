# TK-4 · Toàn bộ lô lo6 bị nâng độ cao Z lên +0,45 m so với mặt đường (L-Z)

- **Mã:** TK-4
- **Batch:** lo6
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ `192` box của `lo6` (cả `Car`, `Cyclist`, `Pedestrian`) bị nâng cao lơ lửng hơn mặt đường khoảng `+0,45 m`: `Car` có `median_base = -1,23 m`, `base − ground_z = +0,518 m` (`E2 = 71,1%`); `Cyclist` có `base − ground_z = +0,555 m` (`E2 = 67,8%`); `Pedestrian` có `base − ground_z = +0,873 m` (`E2 = 80,0%`).
- **Bằng chứng:** `ket-qua/batch_report.json` (`lo6`, `batch_rule_base`: `median_base_car = -1,23`, `median_base_minus_ground_car = 0,518`, `e2_rate_car = 0,711`; `median_base_minus_ground_cyclist = 0,555`, `e2_rate_cyclist = 0,678`); `ket-qua/audit_log.csv` dòng 23–25 (Vòng 2, `P1` kiểm 3 box `s05f41:p7`, `s01f43:p23`, `s04f47:p8` có `base − ground_z = +0,55` đến `+0,60 m`, đều dính `E2`).
- **Ví dụ:** `s05f41:p7` (`Car`, `pp_id=500`, `d=6,3 m`, `base − ground_z = +0,57 m → +0,12 m`, `pts 2381 → 2841`), `s01f43:p23` (`Cyclist`, `pp_id=99`, `d=9,5 m`, `base − ground_z = +0,55 m → +0,10 m`, `pts 354 → 528`), `s04f47:p8` (`Car`, `pp_id=558`, `d=7,6 m`, `base − ground_z = +0,60 m → +0,15 m`).
- **Tác động:** Ảnh hưởng toàn bộ `192` box của `lo6`. Nếu Release bản gốc, `> 70%` box vi phạm `E2` (`|base − ground_z| > 0,3 m`) và lệch tâm 3D `> 0,3 m`.
- **Đề nghị:** Kiểm tra lại tham số độ cao cảm biến LiDAR (`z_offset`) và mặt phẳng đất đầu vào cho đợt xuất dữ liệu `lo6`.
- **Đã làm:** Chạy `scripts/fix_lot.py data/lo6/prelabel.json --out ket-qua/lo6_fixed.json --dz -0.45`. Sau sửa, `Car` `base − ground_z` giảm từ `+0,518 m` về `+0,068 m` (`E2` giảm `71,1% → 27,3%`), `Cyclist` giảm `+0,555 m → +0,105 m`, tổng điểm LiDAR trong box đạt cực đại (`Car` `34.106 → 38.399`, `Cyclist` `6.237 → 7.331`), `batch_report_sau_sua.json` hết cờ (`L-NONE`), đã xác minh trên 2 box khác (`s01f56:p6`, `s04f47:p5`).

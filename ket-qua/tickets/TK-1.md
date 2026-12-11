# TK-1 · Lô lo1 bị dịch lệch vị trí ngang toàn lô (L-XY)

- **Mã:** TK-1
- **Batch:** lo1
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-XY
- **Hiện tượng:** Toàn bộ 220 box của `lo1` (`Car`, `Cyclist`, `Pedestrian`) bị dịch ngang khoảng `(+0,40 m, -0,35 m)` trên mặt phẳng XY so với cụm điểm LiDAR thực tế (`Cyclist median_dx_dy = (+0,212, -0,239 m)`, `E6` ở `Car` tăng lên `8,5%`, `Pedestrian` lên `22,2%`).
- **Bằng chứng:** `ket-qua/batch_report.json` (`lo1`, `batch_rule_xy`: `xy_offset_cyclist = 0,319 m`, dịch ngược `(-0,318, +0,358 m)` làm tổng điểm trong box Cyclist tăng `+72,2%`); `ket-qua/audit_log.csv` dòng 2–4 (Vòng 2, `P2` mở 3 box `s03f49:p7`, `s01f29:p37`, `s03f49:p39` thấy cả `Cyclist` và `Car` đều trượt khỏi cụm điểm LiDAR cùng một hướng `+x, -y`).
- **Ví dụ:** `s03f49:p7` (`Cyclist`, `pp_id=823`, `d=7,9 m`), `s01f29:p37` (`Cyclist`, `pp_id=339`, `d=8,7 m`), `s03f49:p39` (`Car`, `pp_id=201`, `d=15,3 m`).
- **Tác động:** Ảnh hưởng toàn bộ `220` box của `lo1` (`142 Car`, `69 Cyclist`, `9 Pedestrian`). Nếu Release bản gốc, phần lớn box sẽ lệch tâm `> 0,3 m` (`E7`) và tụt IoU BEV, làm sai lệch nặng dữ liệu huấn luyện.
- **Đề nghị:** Kiểm tra lại ma trận hiệu chuẩn ngoại tham số LiDAR–xe và phép chuyển tọa độ XY trước khi chạy suy luận pre-label cho các chuỗi frame thuộc lô `lo1`.
- **Đã làm:** Chạy `scripts/fix_lot.py data/lo1/prelabel.json --out ket-qua/lo1_fixed.json --dx -0.4 --dy 0.35`. Sau sửa, tổng điểm LiDAR trong `Car` tăng `25.086 → 36.277` (`+44,6%`), `Cyclist` tăng `5.164 → 8.935` (`+73,0%`), `E6` trên `Cyclist` và `Pedestrian` giảm về `0%`, `batch_report_sau_sua.json` hết cờ (`L-NONE`), đã xác minh lại trên 2 box khác (`s04f15:p22`, `s05f39:p24`).

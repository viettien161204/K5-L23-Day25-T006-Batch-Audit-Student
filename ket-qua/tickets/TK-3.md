# TK-3 · Lớp Car trong lô lo4 bị co nhỏ kích thước đồng loạt ~0,86× (L-SIZE)

- **Mã:** TK-3
- **Batch:** lo4
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** Toàn bộ `135` box `Car` trong `lo4` bị thu nhỏ đồng loạt cả 3 chiều với trung vị chỉ còn `3,54 × 1,49 × 1,27 m` (`0,0%` nằm trong Bảng 4.3, `35,6%` dính cờ `E3`), nhỏ hơn `~14%` (`0,85–0,87×`) so với trung vị `Car` của các lô PointPillars còn lại (`~4,06 × 1,74 × 1,49 m`), trong khi `Cyclist` và `Pedestrian` bình thường.
- **Bằng chứng:** `ket-qua/batch_report.json` (`lo4`, `batch_rule_size`: `median_lwh_car = [3.54, 1.486, 1.274]`, `in_table43_car = 0.0`, `e3_rate_car = 0.356`, `n_car = 135`); `ket-qua/audit_log.csv` dòng 15–17 (Vòng 2, `P4` kiểm 3 box `s03f52:p15`, `s04f27:p10`, `s03f52:p42` dài chỉ `3,41–3,66 m`, số điểm LiDAR nằm trong box bị cắt hụt nặng).
- **Ví dụ:** `s03f52:p15` (`Car`, `pp_id=31`, `l=3,55 m`, sau sửa `4,12 m`, `pts 361 → 962`), `s04f27:p10` (`Car`, `pp_id=626`, `l=3,66 m`, sau sửa `4,24 m`, `pts 271 → 853`), `s03f52:p42` (`Car`, `pp_id=526`, `l=3,41 m`, sau sửa `3,96 m`, `pts 193 → 696`).
- **Tác động:** Ảnh hưởng `135/170` box (`79,4%`) của `lo4`. Nếu Release bản gốc, mọi box `Car` đều lệch kích thước `> 0,2 m` mỗi cạnh (`E3`), làm giảm mạnh IoU 3D và làm sai kích thước vật cản.
- **Đề nghị:** Rà soát cấu hình anchor size và hệ số chuẩn hóa kích thước (`l, w, h`) cho class `Car` ở cấu hình suy luận đã dùng để tạo `lo4`.
- **Đã làm:** Chạy `scripts/fix_lot.py data/lo4/prelabel.json --out ket-qua/lo4_fixed.json --class Car --scale-l 1.16 --scale-w 1.16 --scale-h 1.16 --keep-base`. Sau sửa, trung vị `Car` về `4,11 × 1,72 × 1,48 m`, tỉ lệ trong Bảng 4.3 tăng `0% → 53%`, `E3` giảm `35,6% → 0,7%`, tổng điểm trong box tăng `17.763 → 40.002`, `batch_report_sau_sua.json` hết cờ (`L-NONE`), đã xác minh trên 2 box khác (`s05f09:p19`, `s02f27:p9`).

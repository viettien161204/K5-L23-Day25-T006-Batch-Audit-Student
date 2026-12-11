# TK-2 · Lớp Cyclist trong lô lo3 bị ngược hướng yaw 180° (L-YAW)

- **Mã:** TK-2
- **Batch:** lo3
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-YAW
- **Hiện tượng:** Toàn bộ `38` box `Cyclist` trong `lo3` bị đảo hướng yaw `180°` (`π` rad) so với chiều di chuyển thật, khiến `7/10` (`70%`) cặp `Cyclist–Car` song song trong bán kính `8 m` bị ngược hướng `> 135°` (trong khi `Car` bình thường).
- **Bằng chứng:** `ket-qua/batch_report.json` (`lo3`, `batch_rule_yaw`: `n_pairs_8m = 17`, `n_parallel_8m = 10`, `n_reversed_135 = 7`, `rev_rate_parallel = 0,700`, `rev_rate_all = 0,412` cao nhất trong 6 lô); `ket-qua/audit_log.csv` dòng 10–12 (Vòng 2, `P3` mở 3 box `s03f14:p25`, `s03f14:p17`, `s03f45:p3`, đối chiếu trên 7 ảnh camera xác nhận mũi box chỉ ngược về đuôi xe máy/xe đạp).
- **Ví dụ:** `s03f14:p25` (`Cyclist`, `pp_id=787`, lệch `177°` so với `Car p4`), `s03f14:p17` (`Cyclist`, `pp_id=101`, lệch `177°` so với `Car p4`), `s03f45:p3` (`Cyclist`, `pp_id=957`, lệch `176°` so với `Car p39`).
- **Tác động:** Ảnh hưởng `38` box `Cyclist` trên cả 6 frame của `lo3`. Nếu Release bản gốc, toàn bộ vector hướng của `Cyclist` sai 180° (`E1`), gây nguy hiểm nghiêm trọng cho bài toán dự đoán quỹ đạo.
- **Đề nghị:** Kiểm tra lại bước ánh xạ góc yaw (`+π` hoặc đổi dấu góc) cho riêng class `Cyclist` trong pipeline hậu xử lý pre-label trước khi đóng gói vào hệ tọa độ VF.
- **Đã làm:** Chạy `scripts/fix_lot.py data/lo3/prelabel.json --out ket-qua/lo3_fixed.json --class Cyclist --dyaw 3.141593`. Sau sửa, `rev_rate_parallel` giảm từ `70%` xuống `30%`, `rev_rate_all` giảm từ `41,2%` xuống `17,6%`, `batch_report_sau_sua.json` hết cờ (`L-NONE`), đã xác minh lại trên 2 box khác (`s03f45:p29`, `s01f33:p23`).

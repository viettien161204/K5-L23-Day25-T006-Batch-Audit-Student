# Quyết định cho 6 batch · Nhóm T006

Seed QC: `random.seed("T006")` · lệnh: `python scripts/qc_sample.py draw data --group T006 --fixed ket-qua --out ket-qua/qc.csv` · số box: 60 (mỗi lô từ 9 đến 12 box trong bán kính 50 m, rút trên 6 tệp cuối `lo1_fixed.json` … `lo6_fixed.json` sau cả bước sửa cả lô bằng script và rà soát tinh chỉnh trên CVAT).

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | **Release** | `L-XY` (đã sửa trong `lo1_fixed.json`) | 0/10 (1 `nhe`: `E2`) | 0 | cảm biến | Dịch `dx=-0,4, dy=+0,35` + P2 lọc 162 box rác (`med score 0,34`) & xoay 3 Car → `58` box (`Car in43=75%`, `base=-1,71 m`), `batch_report_sau_sua = L-NONE`, QC 10 box đạt |
| lo2 | **Release** | `L-NONE` (tinh chỉnh lẻ trong `lo2_fixed.json`) | 0/10 (2 `nhe`: `E3` Cyclist bị che) | 0 | model | Lô sạch; P5 xác nhận camera (`s01f44:p34` là người đạp xe bị hàng rào che, không phải box ma), sửa 6 box lẻ & xóa 1 box >50 m → `114` box ≤50 m, QC 10 box đạt |
| lo3 | **Release** | `L-YAW` trên `Cyclist` (đã sửa trong `lo3_fixed.json`) | 0/12 (1 `nhe`: `E2`) | 0 | quy trình | Xoay `Cyclist` `dyaw=+π` + P3 xác nhận CVAT giữ nguyên 21 Cyclist, xóa 110 box rác (`med score 0,38`), thêm 9 xe thiếu & sửa 8 box → `82` box (`rev_rate=0%`, `Car in43=71%`), QC 12 box đạt |
| lo4 | **Release** | `L-SIZE` trên `Car` (đã sửa trong `lo4_fixed.json`) | 0/9 | 0 | model | Phóng `Car` `1,16× --keep-base` + P4 lọc 85 box rác (`med score 0,40`) & sửa 4 box → `85` box (`Car 4,26 × 1,78 × 1,50 m`, `in43=77%`, `base=-1,71 m`), QC 9 box đạt |
| lo5 | **Release** | `L-NONE` (tinh chỉnh lẻ trong `lo5_fixed.json`) | 0/10 (2 `nhe`: 1 `E3`, 1 `E6`) | 0 | model | Lô sạch; P5 xác nhận camera & xóa 8 box ma (`med=2 pts`, gồm `s04f13:p28` & `p7`) + sửa 5 box lẻ → `174` box (`Car in43=70%`), QC 10 box đạt |
| lo6 | **Release** | `L-Z` toàn lô (đã sửa trong `lo6_fixed.json`) | 0/9 (1 `nhe`: `E6`) | 0 | cảm biến | Hạ `dz=-0,45 m` + P1 kiểm Job 78 CVAT xóa 124 box rác (`med score 0,38`), thêm 3 xe thiếu & sửa 7 box → `71` box (`Car in43=63%`, `base=-1,71 m`), QC 9 box đạt |

Luật quyết định nhóm dùng: **Giữ nguyên luật trong README** — quyết định áp dụng cho tệp cuối sau khi sửa (`lo1_fixed.json` … `lo6_fixed.json`). Tổng cờ box trên cả 6 lô giảm mạnh từ **`516`** (bản gốc) → **`395`** (sau sửa script) → **`125`** (sau rà soát CVAT); `batch_report_sau_sua.json` báo `L-NONE` cho toàn bộ 6 lô và mẫu QC 60 box có **0 lỗi `nang`, 0 lỗi `chinh`**, nên cả 6 lô đều đủ điều kiện **Release**.

# Báo cáo lỗi model · Nhóm T006

## 1. Tóm tắt

Qua kiểm định 6 lô pre-label 3D (`lo1`–`lo6`, tổng `1.060` box trong bán kính 50 m) bằng script [src/batch_checks.py](../../src/batch_checks.py) và soi kiểm chứng `26/40` lượt trên CVAT, nhóm phát hiện **4 lô bị lỗi cả lô** và **2 lô sạch (`L-NONE`)**:
- **`lo1` (`L-XY`, toàn lô):** Toàn bộ 220 box bị dịch ngang khoảng `(+0,40, -0,35 m)` so với cụm điểm LiDAR. Đã sửa bằng `fix_lot.py --dx -0.4 --dy 0.35` (`lo1_fixed.json`), tổng điểm LiDAR trong box Cyclist tăng `+72,2%` và Car tăng `+44,6%`.
- **`lo3` (`L-YAW`, class `Cyclist`):** 38 box `Cyclist` bị ngược hướng 180° (`7/10` cặp song song `≤ 8 m` ngược `> 135°` so với `Car`). Đã sửa bằng `--class Cyclist --dyaw 3.141593` (`lo3_fixed.json`), tỉ lệ ngược hướng giảm từ `70%` xuống `30%`.
- **`lo4` (`L-SIZE`, class `Car`):** 135 box `Car` bị co nhỏ đồng loạt `~0,86×` (`3,54 × 1,49 × 1,27 m`, `0%` trong Bảng 4.3). Đã sửa bằng `--class Car --scale-l 1.16 --scale-w 1.16 --scale-h 1.16 --keep-base` (`lo4_fixed.json`), tỉ lệ trong Bảng 4.3 tăng lên `53%` và `E3` giảm từ `35,6%` xuống `0,7%`.
- **`lo6` (`L-Z`, toàn lô):** Toàn bộ 192 box bị nâng cao `~+0,45 m` so với mặt đường (`Car base − ground_z = +0,518 m`, `E2 = 71,1%`). Đã sửa bằng `--dz -0.45` (`lo6_fixed.json`), `base − ground_z` về `+0,068 m` và `E2` giảm còn `27,3%`.
- **`lo2` và `lo5` (`L-NONE`):** Không có lỗi cả lô; chỉ còn các lỗi lẻ của model (`E6` box ít điểm ở vùng xa 30–50 m, `E2` cục bộ ở xe/người trên vỉa hè). Sau khi sửa 4 lô trên, `batch_report_sau_sua.json` trả về `L-NONE` cho cả 6 lô (tổng cờ box giảm từ `516` xuống `395`).

## 2. Lỗi theo class × khoảng cách × batch

Số liệu dạng `số box bị gắn cờ / tổng số box (tỉ lệ %)` từ `ket-qua/flags.csv` (trước sửa, gồm các mã `E2`, `E3`, `E6`) trên bán kính `≤ 50 m`:

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | 10/29 (34%) | 22/55 (40%) | 24/57 (42%) | `flags.csv` (`E2:50, E6:12, E3:1`) + `L-XY` |
| lo1 | Cyclist | 7/9 (78%) | 23/35 (66%) | 8/25 (32%) | `flags.csv` (`E2:35, E6:4`) + `L-XY` |
| lo1 | Pedestrian | 0/1 (0%) | 2/3 (67%) | 4/5 (80%) | `flags.csv` (`E2:5, E6:2, E3:1`) |
| lo2 | Car | 1/17 (6%) | 3/17 (18%) | 4/27 (15%) | `flags.csv` (`E2:7, E3:1`) |
| lo2 | Cyclist | 0/3 (0%) | 5/16 (31%) | 4/11 (36%) | `flags.csv` (`E3:8, E2:5`) |
| lo2 | Pedestrian | 1/3 (33%) | 0/5 (0%) | 1/5 (20%) | `flags.csv` (`E2:2, E6:1`) |
| lo2 | Truck | 0/3 (0%) | 1/3 (33%) | 0/2 (0%) | `flags.csv` (`E2:1`) |
| lo2 | Bus | 0/0 (—) | 0/0 (—) | 1/2 (50%) | `flags.csv` (`E3:1`) |
| lo3 | Car | 4/31 (13%) | 6/43 (14%) | 23/64 (36%) | `flags.csv` (`E2:30, E6:4, E3:1`) |
| lo3 | Cyclist | 4/9 (44%) | 5/15 (33%) | 6/14 (43%) | `flags.csv` (`E2:15`) + `batch_report.json` (`L-YAW` 7/10) |
| lo3 | Pedestrian | 0/0 (—) | 1/3 (33%) | 2/4 (50%) | `flags.csv` (`E2:2, E3:1`) |
| lo4 | Car | 17/28 (61%) | 24/51 (47%) | 24/56 (43%) | `flags.csv` (`E3:48, E2:36, E6:9`) + `L-SIZE` |
| lo4 | Cyclist | 3/4 (75%) | 10/16 (62%) | 1/10 (10%) | `flags.csv` (`E2:14`) |
| lo4 | Pedestrian | 0/0 (—) | 0/2 (0%) | 2/3 (67%) | `flags.csv` (`E2:2, E3:1`) |
| lo5 | Car | 8/29 (28%) | 17/36 (47%) | 16/58 (28%) | `flags.csv` (`E2:36, E6:10`) |
| lo5 | Cyclist | 3/4 (75%) | 9/24 (38%) | 6/21 (29%) | `flags.csv` (`E2:18`) |
| lo5 | Pedestrian | 2/2 (100%) | 3/6 (50%) | 2/2 (100%) | `flags.csv` (`E2:7, E3:3`) |
| lo6 | Car | 29/32 (91%) | 32/51 (63%) | 32/45 (71%) | `flags.csv` (`E2:91, E6:8`) + `L-Z` |
| lo6 | Cyclist | 9/9 (100%) | 25/31 (81%) | 6/19 (32%) | `flags.csv` (`E2:40`) + `L-Z` |
| lo6 | Pedestrian | 0/0 (—) | 2/3 (67%) | 2/2 (100%) | `flags.csv` (`E2:4`) + `L-Z` |

**Xu hướng chung của model (lỗi lẻ còn lại sau khi gỡ lỗi cả lô):**
- **Phân bố khoảng cách:** Tỉ lệ cờ lỗi ở `Car` tăng mạnh ở vùng `30–50 m` (ví dụ `lo3 Car` tăng từ `13%` ở `<15 m` lên `36%` ở `30–50 m`) do mật độ tia LiDAR thưa, phát sinh box ma/ít điểm (`E6`: tổng `50` box trên 6 lô, trong đó `lo5` có `10` Car `E6`, `lo6` có `8` Car `E6`, `lo3` có `4` Car `E6`).
- **Xu hướng chung của model (bổ sung từ rà soát trực quan 5 thành viên trên CVAT):**
  - **Rất nhiều box rác / false positive ở điểm tin cậy thấp (`pp_score < 0,45`):** Khi 5 thành viên kiểm chứng trên CVAT (đối chiếu 7 ảnh camera + LiDAR), các lô dùng PointPillars (`lo1`, `lo3`, `lo4`, `lo6`) đều xuất hiện hàng chục đến hơn một trăm box rác đặt nhầm vào cây cối, hàng rào, tường nhà với trung vị `pp_score = 0,34–0,40` (trong khi các xe thật nhóm giữ lại có trung vị `pp_score = 0,85–0,89`). Cụ thể nhóm đã lọc bỏ `162` box rác ở `lo1`, `110` ở `lo3`, `85` ở `lo4`, `124` ở `lo6`, và `8` box ma (`med=2` điểm, xác nhận trên camera như `lo5 s04f13:p28`) ở `lo5`.
  - **Thiếu xe thật (`E5`) và ngược hướng lẻ (`E1`):** Model vẫn bỏ sót xe thật gần/rõ (P3 bổ sung `9` xe thiếu có `101–1.005` điểm LiDAR ở `lo3`; P1 bổ sung `3` xe thiếu có `157–2.389` điểm ở `lo6`), đồng thời sinh lỗi ngược hướng lẻ trên vài `Car` (`lo1`: 3 xe, `lo3`: 5 xe, `lo6`: 3 xe) và nhầm class (`lo2 s01f44:p26` Cyclist→Pedestrian, `lo6 s05f41` Car→Cyclist).
  - **Sau cả 2 bước sửa (script + rà soát CVAT):** Tổng cờ box giảm mạnh từ **`516` → `395` → `125`**, `batch_report_sau_sua.json` hết sạch cảnh báo (`6/6` lô về `L-NONE`), trung vị chiều dài `Car` về sát chuẩn VF (`4,12–4,39 m`, `in43 = 63–77%`), và đáy box `Car` về đúng mặt đường (`-1,71` đến `-1,75 m`).

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | cảm biến | Toàn bộ 3 class (`Car`, `Cyclist`, `Pedestrian`) cùng dịch một vector cố định `(+0,40, -0,35 m)` trên mặt phẳng XY — đặc trưng của sai lệch hiệu chuẩn ngoại tham số LiDAR/trục tọa độ đầu vào (`batch_report.json`: dịch ngược tăng `+72,2%` điểm Cyclist, `+44,6%` điểm Car). |
| lo2 | model | Không có lỗi cả lô (`L-NONE`, `score=null`, `E6=0%` trên Car/Cyclist). Chỉ còn vài `Cyclist` thấp hơn biên `1,4 m` của Bảng 4.3 (`E3=26,7%`, `in43=53%`) và vài điểm lẻ. |
| lo3 | quy trình | Chỉ riêng class `Cyclist` bị đảo hướng đúng `180°` (`π` rad) trong khi `Car` cùng khung hình vẫn đúng hướng (`7/10` cặp song song ngược `>135°`, làn `y<-1,5` có `9/10` Cyclist quay 180° ngược với Car `25/31` quay 0°) — dấu hiệu lỗi quy ước trục yaw cho 1 class trong bước hậu xử lý/chuyển đổi dữ liệu. |
| lo4 | model | Chỉ riêng class `Car` (`n=135`) bị co nhỏ đồng loạt `~0,86×` cả 3 chiều (`3,54 × 1,49 × 1,27 m`, `0%` trong Bảng 4.3) trong khi `Cyclist` và `Pedestrian` vẫn bình thường — dấu hiệu cấu hình anchor/hệ số scale class `Car` của model bị sai khi suy luận lô này. |
| lo5 | model | Không có lỗi cả lô (`L-NONE`). Các lỗi lẻ gồm `10` box `Car` ít điểm `E6` ở vùng xa `30–50 m` và biến động độ cao trên mẫu nhỏ `Pedestrian` (`n=10`, phân tán `-0,45` đến `+1,06 m`). |
| lo6 | cảm biến | Toàn bộ 3 class cùng bị nâng cao `~+0,45 m` theo trục Z (`Car base − ground_z = +0,518 m`, `Cyclist +0,555 m`, `Pedestrian +0,873 m`, `E2 ≈ 70%`) — đặc trưng của sai lệch cao độ gắn cảm biến LiDAR hoặc tham số mặt đất của pipeline thu/xử lý. |

## 4. So với Day 24

Đối chiếu trực tiếp với kết quả và các điểm yếu thật của nhóm T006 ở Day 24 (`ket-qua/gold_report.md` và `ket-qua/script_report.md` Day 24, nơi nhóm giảm lỗi audit từ `151` ở Vòng 1 xuống `14` ở Vòng 2):
1. **Lỗi đáy box (`E2`) và hộp ít điểm/box ma (`E6`) của PointPillars lặp lại mạnh hơn ở quy mô lô:** Ở Day 24, điểm yếu lớn nhất của nhóm ở Vòng 1 là `151` lỗi audit tập trung chủ yếu vào `E2` và `E6` ở vùng `40–50 m` (đặc biệt ở `L5` có tới `82` cờ trên `190` box `r0` từ pre-label). Sang Day 25, ngoài lỗi lẻ `E6` ở vùng xa lặp y hệt (`50` cờ `E6` và `489` box rác điểm tin cậy thấp `0,34–0,40` bị lọc bỏ), lỗi `E2` còn xuất hiện ở cấp độ **cả lô** tại `lo6` (toàn bộ `192` box nâng lên `+0,45 m`), khiến nếu sửa từng box như Day 24 sẽ rất tốn công và dễ làm nghiêng khung (ở Day 24 `L1` nhóm từng bị `6` hộp nghiêng pitch/roll khi kéo tay).
2. **Bỏ sót vật nhỏ/lớn (`E5`) và giới hạn cờ nhầm của script trên xe bị che:** Ở Day 24, khi đo frame `s01f02` (T1), cả `4` box phải vẽ thêm (`E5`) đều là `Bus`, `Cyclist` và `Pedestrian`, còn ở Vòng 2 script `checks.py` sinh `46` cờ nhầm (`60 - 14`) chủ yếu trên các xe bị che một phần. Sang Day 25, điểm yếu tương tự lặp lại rõ ràng: model vẫn bỏ sót xe thật (`9` xe ở `lo3`, `3` xe ở `lo6`), đồng thời ở `lo2` (`s01f44:p34`) một xe đạp bị hàng rào che nửa dưới dễ bị nhầm là box ma nếu không mở camera xác nhận, còn `lo1` Cyclist đỗ sát vỉa hè tạo cờ nhầm `E2` nếu ngưỡng `ground_z` đặt quá chặt.

## 5. Chưa xem

- **Box ngoài bán kính 50 m** (ví dụ `31` box ở `lo2` và `1` box ở `lo1` có `hypot(x, y) > 50 m`): nằm ngoài phạm vi đánh giá 50 m của bài lab nên script và QC không kiểm.
- **Tỉ lệ bỏ sót vật thật (`E5`) và đánh dấu bị che (`E8`) trên toàn bộ 36 frame:** Script chỉ phát hiện trên box đã có (không biết vật không có box), nên nhóm mới chỉ kiểm `E5`/`E8` trên các frame mở trong 26 lượt soi T4 và 60 box QC ở T6, chưa rà soát 100% toàn bộ cảnh.
- **Lớp mẫu rất nhỏ (`Bus` n=2 ở `lo2`, `Pedestrian` n=5–13 ở các lô):** Số lượng quá ít để khẳng định xu hướng thống kê cấp lô bằng script; nhóm chỉ kiểm chứng bổ sung khi bốc trúng trong mẫu QC.

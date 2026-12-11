# TK-5 · Lỗi lẻ của model PointPillars: box ít điểm / nghi box ma (E6) ở khoảng cách 30–50 m

- **Mã:** TK-5
- **Batch:** lo5 (lặp tương tự trên lo1, lo3, lo4, lo6)
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở
- **Kiểu:** E6
- **Hiện tượng:** Model PointPillars sinh ra hàng loạt box ma / false positive (gồm `50` box có `< 5` điểm LiDAR `E6` như `lo5 s04f13:p28` chỉ có `2` điểm giữa vùng `71` điểm mặt đường trống trên camera, và hàng trăm box rác `pp_score = 0,10–0,45` đặt nhầm lên cây/hàng rào/vỉa hè trong khi xe thật có `med pp_score = 0,85–0,89`), đồng thời bỏ sót xe thật (`E5`: `9` xe ở `lo3` có `101–1.005` điểm, `3` xe ở `lo6` có `157–2.389` điểm).
- **Bằng chứng:** `ket-qua/flags.csv` (50 cờ `E6`: `lo1=18`, `lo5=10`, `lo4=9`, `lo6=8`, `lo3=4`, `lo2=1`); kiểm chứng trực quan 5 thành viên trên CVAT (đối chiếu 7 camera): P5 xác nhận `lo5 s04f13:p28` (`pp_id=948`) và `p7` (`pp_id=235`) ở làn đường trống không có xe; P1–P4 lọc bỏ tổng cộng `489` box rác (`lo1:162`, `lo3:110`, `lo4:85`, `lo5:8`, `lo6:124`) có trung vị điểm tin cậy `0,34–0,40`.
- **Ví dụ:** Box ma `lo5 s04f13:p28` (`Car`, `pp_id=948`, 2 điểm LiDAR, camera trống), `lo5 s04f13:p7` (`pp_id=235`), `lo5 s01f18:p9` (`pp_id=338`); bỏ sót xe thật ở `lo3` (`9` xe thêm mới) và `lo6` (`3` xe thêm mới trên Job 78).
- **Tác động:** Không phải lỗi hình học cả lô, nhưng làm bùng nổ số box rác (`>50%` tổng số pre-label ở các lô PointPillars), khiến chi phí xóa box ma (`0,3` công/box) và thêm box thiếu (`1,0` công/box) tăng rất cao nếu không nâng ngưỡng `min_score`.
- **Đề nghị:** Đội model nâng ngưỡng lọc hậu xử lý `min_score` lên khoảng `0,45–0,50` (kết hợp lọc số điểm tối thiểu trong box theo khoảng cách `> 30 m`) và tinh chỉnh lại recall ở các vùng có vật lớn bị che một phần.
- **Đã làm:** Cả 5 thành viên đã rà soát trực tiếp trên CVAT để xóa các box rác/box ma đã xác nhận, sửa các box lệch hướng/nhầm class lẻ và bổ sung các xe thật bị thiếu trong `lo1_fixed.json` … `lo6_fixed.json`, kéo tổng cờ box trên cả 6 lô từ `516` xuống `125`.

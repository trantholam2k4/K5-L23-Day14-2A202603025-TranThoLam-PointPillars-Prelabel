# Báo cáo Day 14 — Trần Thọ Lâm — 2A202603025

- Mã học viên dùng với `--student`: `025`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Giữ nguyên ngưỡng lọc thấp (`score_thr=0.1`, `min_points=0`) hoặc tinh chỉnh nhóm hậu xử lý kích thước (`size_pad_m` / ngưỡng phân lớp) thay vì tăng `score_thr` hay `min_points`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ở cấu hình gốc trên 3 frame tập A (`s03f10`, `s04f31`, `s05f12`), số hộp thừa là `xóa = 0`, trong khi có `thêm = 1` vật thể bị sót (ở `s05f12`, GT 35 vs dự đoán 34) và `sửa = 2` hộp sai lệch kích thước/lớp (ở `s03f10` có `cảnh báo kích thước=2`). Vì vậy, tăng `score_thr` hoặc `min_points` không giảm được lỗi xóa mà ngược lại có nguy cơ lọc mất thêm vật thể thật làm tăng hệ số phạt nặng `1.0·thêm`.

## 2. Tập A: sửa tay và tune

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 0 | 1 | 2 | 2.0 |
| `best_config.json` | 0 | 1 | 2 | 2.0 |

- Tham số đã đổi trong `best_config.json`: Không có tham số nào thay đổi so với cấu hình gốc (`score_thr=0.1`, `min_points=0`, `size_pad_m=0.1`, `thr_car=0.1`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s03f10: cấu hình chọn {'score_thr': '0.1', 'min_points': '0', 'size_pad_m': '0.1', 'thr_car': '0.1'} → 1.0 (tốt nhất có thể 1.0)
  s04f31: cấu hình chọn {'score_thr': '0.1', 'min_points': '0', 'size_pad_m': '0.1', 'thr_car': '0.1'} → 0.0 (tốt nhất có thể 0.0)
  s05f12: cấu hình chọn {'score_thr': '0.1', 'min_points': '0', 'size_pad_m': '0.1', 'thr_car': '0.1'} → 1.0 (tốt nhất có thể 1.0)

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603025/compare/s03f10.jpg)

- `scripts/pp_compare.py` báo giảm **0%** công sửa trên tập A (tổng chi phí giữ nguyên `2.0` so với cấu hình gốc `2.0` trên cả 3 frame: `s03f10 = 1.0`, `s04f31 = 0.0`, `s05f12 = 1.0`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng**. Trên tập A, cấu hình gốc có `xóa = 0`, `thêm = 1`, `sửa = 2` (tổng chi phí `2.0`). Khi thử nâng ngưỡng tin cậy (`score_thr` từ `0.2` lên `0.5` hoặc `thr_car = 0.3`) hay tăng `min_points` (`5`, `10`), số hộp cần xóa vẫn bằng `0` nhưng số vật thể thật bị bỏ sót tăng vọt (`thêm` tăng từ `1` lên `2 → 28`), kéo tổng chi phí tăng lên `3.0 → 29.5`. Còn khi thử nới `size_pad_m` (`0.1` đến `0.25`), số hộp `xóa / thêm / sửa` vẫn giữ nguyên `0 / 1 / 2` nên cấu hình gốc vẫn là lựa chọn tối ưu nhất.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603025/frames_B.txt --config d14_2A202603025/best_config.json --gt d14_2A202603025/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| [Chờ Bước 9] | [Chờ Bước 9] | [Chờ Bước 9] | [Chờ Bước 9] |

- Loại box tốn công sửa nhất ở tập B: [Nhận xét sau khi hoàn thành sửa tay 12 frame tập B trên CVAT]

## 5. Giới hạn

- Bộ tham số `best_config.json` chỉ được tinh chỉnh trên 3 frame của tập A (`s03f10`, `s04f31`, `s05f12`), mẫu nhỏ nên dễ bị quá khớp (overfit) vào mật độ vật thể của riêng 3 khung hình này khi áp dụng sang 12 frame tập B.
- Trọng số PointPillars pre-trained từ bộ dữ liệu KITTI chỉ có 3 lớp (`Car`, `Cyclist`, `Pedestrian`) và vùng nhìn hình nón phía trước ($0\text{–}69.12\text{ m}$), nên phải xoay 4 lượt (`passes=4`) để phủ vòng tròn $50\text{ m}$ quanh xe VF và dùng luật kích thước hậu xử lý để suy đoán `Truck`/`Bus`, dẫn đến dễ sai lệch kích thước hoặc tách hộp với các xe cỡ lớn.
- Công thức `correction_cost = 0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ là thước đo xấp xỉ trên bài lab, chưa phản ánh trực tiếp thời gian thao tác chuột/phím tắt thực tế của người gán nhãn trong từng tình huống bị che khuất hoặc điểm LiDAR thưa.
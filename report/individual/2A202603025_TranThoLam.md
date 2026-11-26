# Báo cáo Day 14 — Trần Thọ Lâm — 2A202603025

- Mã học viên dùng với `--student`: `025`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Giữ nguyên ngưỡng lọc thấp (`score_thr=0.1`, `min_points=0`) hoặc tinh chỉnh nhóm hậu xử lý kích thước (`size_pad_m` / ngưỡng phân lớp) thay vì tăng `score_thr` hay `min_points`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ở cấu hình gốc trên 3 frame tập A (`s03f10`, `s04f31`, `s05f12`), số hộp thừa là `xóa = 0`, trong khi có `thêm = 1` vật thể bị sót (ở `s05f12`, GT 35 vs dự đoán 34) và `sửa = 2` hộp sai lệch kích thước/lớp (ở `s03f10` có `cảnh báo kích thước=2`). Vì vậy, tăng `score_thr` hoặc `min_points` không giảm được lỗi xóa mà ngược lại có nguy cơ lọc mất thêm vật thể thật làm tăng hệ số phạt nặng `1.0·thêm`.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 7 | 3 | 1 | 5.6 |
| `best_config.json` | 7 | 3 | 1 | 5.6 |

- Tham số đã đổi trong `best_config.json`: Không có tham số nào thay đổi so với cấu hình gốc (`score_thr=0.1`, `min_points=0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

    s01f09: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 3.4 (tốt nhất có thể 3.4)
    s03f40: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 0.3 (tốt nhất có thể 0.3)
    s04f48: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 1.9 (tốt nhất có thể 1.9)

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình ổn định tuyệt đối trên cả 3 frame tập A (`s01f09`, `s03f40`, `s04f48`), chi phí leave-one-out bằng đúng `oracle` (tốt nhất có thể) ở mọi lượt kiểm tra chéo nên tôi giữ cấu hình này làm `best_config.json` cho tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_025/compare/s01f09.jpg)

- `scripts/pp_compare.py` báo giảm **0%** công sửa trên tập A (tổng chi phí giữ nguyên `5.6` so với cấu hình gốc `5.6` trên cả 3 frame: `s01f09 = 3.4`, `s03f40 = 0.3`, `s04f48 = 1.9`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán giữ ngưỡng thấp (`score_thr=0.1`, `min_points=0`) **đúng** về mặt lựa chọn cấu hình. Trên tập A của `025`, cấu hình gốc có `xóa = 7`, `thêm = 3`, `sửa = 1` (tổng chi phí `5.6`). Khi nâng `score_thr` lên `0.2` hoặc `min_points` lên `5`, số hộp thừa vẫn giữ nguyên (`xóa = 7`) nhưng số vật thể thật bị bỏ sót tăng lên (`thêm = 4`), đẩy chi phí lên `6.6`. Khi nâng `score_thr` lên `0.3–0.5`, số hộp xóa giảm từ `7` xuống `5 → 3` nhưng số vật bị bỏ sót tăng vọt (`thêm` từ `3` lên `31 → 44`), làm tổng chi phí tăng lên `33.0 → 53.8`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_025/frames_B.txt --config d14_025/best_config.json --gt d14_025/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 37 | 4 | 1 | 15.6 |

- Loại box tốn công sửa nhất ở tập B: Các box dự đoán thừa (`xóa = 37`, chiếm `11.1 / 15.6` tổng chi phí, tập trung nhiều nhất ở `s02f46` với 14 box và `s02f02`, `s02f19` mỗi frame 6 box) do giữ ngưỡng thấp `score_thr=0.1` làm mô hình nhận nhầm các cụm điểm nhiễu/vật tĩnh ven đường thành `Car` hoặc `Cyclist` có điểm tin cậy thấp, kèm theo 4 vật thể bị bỏ sót (`thêm = 4`, chi phí `4.0`) ở các khung hình đông phương tiện hoặc bị che khuất.

## 5. Giới hạn

- Bộ tham số `best_config.json` chỉ được tinh chỉnh trên 3 frame của tập A (`s01f09`, `s03f40`, `s04f48`), kích thước mẫu nhỏ nên khó đại diện hết mật độ và phân bố vật thể của 12 frame tập B (tập B phát sinh tới 37 box thừa do ngưỡng `score_thr=0.1`).
- Trọng số PointPillars pre-trained từ bộ dữ liệu KITTI chỉ có 3 lớp (`Car`, `Cyclist`, `Pedestrian`) và vùng nhìn hình nón phía trước ($0\text{–}69.12\text{ m}$), nên phải xoay 4 lượt (`passes=4`) để phủ vòng tròn $50\text{ m}$ quanh xe VF và dùng luật kích thước hậu xử lý để suy đoán `Truck`/`Bus`, dẫn đến dễ sai lệch kích thước hoặc tách hộp với các xe cỡ lớn.
- Công thức `correction_cost = 0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ là thước đo xấp xỉ trên bài lab, chưa phản ánh trực tiếp thời gian thao tác chuột và phím tắt thực tế của người gán nhãn trong từng tình huống bị che khuất hoặc điểm LiDAR thưa.
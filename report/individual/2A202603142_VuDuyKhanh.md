# Báo cáo Day 14 — Vũ Duy Khánh — 2A202603142

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `142`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Dự đoán tăng `score_thr` từ 0,1 lên 0,4 sẽ giảm công sửa trên A nhiều hơn chỉ tăng `min_points` lên 5.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Phép đo gốc có 86 hộp cần xóa và 5 hộp cần thêm. Ở s03f57, nhiều hộp Cyclist bao cả bụi hoặc thân cây dù bên trong có hàng chục điểm LiDAR. Vì vậy lọc theo số điểm vẫn có thể giữ chúng. Dự đoán có thể sai nếu tăng ngưỡng điểm tin cậy làm mất nhiều xe hoặc người thật.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |  86 |    5 |   0 |    30,8 |
| `best_config.json` |  21 |   10 |   0 |    16,3 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ 0,1 lên 0,5. `min_points` giữ ở 0.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): 

  ```text
  s02f34: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.7 (tốt nhất có thể 5.0)
  s03f57: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.2 (tốt nhất có thể 6.2)
  s05f37: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.4 (tốt nhất có thể 4.4)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cả ba lượt đều chọn `score_thr=0.5`, `min_points=0`. Chi phí đạt mức thấp nhất trên s03f57 và s05f37. Riêng s02f34 đạt 5,7 so với mức thấp nhất 5,0. Cấu hình này đồng hạng thấp nhất trên toàn tập A với 16,3 điểm.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã chọn trên frame s03f57](../../d14_142/compare/s03f57.jpg)

- `scripts/pp_compare.py` báo giảm 47,1% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán đúng. Chỉ tăng `score_thr` lên 0,4 đưa chi phí xuống 18,2 điểm, còn chỉ tăng `min_points` lên 5 cho 29,6 điểm. Với cấu hình đã chọn, số hộp cần xóa giảm từ 86 xuống 21, số hộp cần thêm tăng từ 5 lên 10 và số hộp cần sửa vẫn là 0.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|  44 |   38 |   2 |    52,2 |

- Loại box tốn công sửa nhất ở tập B: Hộp bị sót cần vẽ thêm. 38 hộp thêm chiếm 38,0 trong tổng 52,2 điểm. 44 hộp xóa chiếm 13,2 điểm và 2 hộp sửa chiếm 1,0 điểm.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): 
	- Tập A chỉ có 3 frame để chọn cấu hình. Một cấu hình có chi phí thấp trên A vẫn có thể cho chi phí cao hơn trên 12 frame của B.
	- Mô hình KITTI dự đoán Car, Pedestrian và Cyclist. Pipeline dùng kích thước để suy ra Truck và Bus nên cần đối chiếu camera để xác nhận lớp.
	- Chi phí dùng trọng số 0,3 cho mỗi hộp xóa, 1,0 cho mỗi hộp thêm và 0,5 cho mỗi hộp sửa. Để suy ra thời gian thao tác cần số đo từ một phiên sửa thực tế.
	- Việc dùng lại dự đoán ngưỡng thấp để tìm ứng viên còn sót có thể thiên lệch kết quả theo các vật mà cùng mô hình đã có khả năng phát hiện.

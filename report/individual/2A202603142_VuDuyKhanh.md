# Báo cáo Day 14 — Vũ Duy Khánh — 2A202603142

**Bản thực nghiệm kỹ thuật do Codex thực hiện.** Chủ tài khoản yêu cầu Codex đối chiếu ảnh camera và LiDAR, sửa nhãn A/B, dự đoán 5b và phân tích kết quả. Nhãn tham chiếu và nội dung dưới đây chưa được học viên kiểm lại.

- Mã học viên dùng với `--student`: `142`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Codex dự đoán tăng `score_thr` từ 0,1 lên 0,4 sẽ giảm công sửa trên A nhiều hơn chỉ tăng `min_points` lên 5. Phép đo gốc có 86 hộp cần xóa và 5 hộp cần thêm. Ở s03f57, nhiều hộp Cyclist bao cả bụi hoặc thân cây dù bên trong có hàng chục điểm LiDAR. Vì vậy lọc theo số điểm vẫn có thể giữ chúng. Dự đoán có thể sai nếu tăng ngưỡng điểm tin cậy làm mất nhiều xe hoặc người thật.

## 2. Tập A: sửa tay và tune

Codex đã đối chiếu từng cuboid trong [job A trên CVAT local](http://localhost:8080/tasks/17/jobs/16) với `pred_A.json`. Bảng dưới ghi trạng thái trước khi có nhãn tham chiếu.

| Frame | Cuboid đã lưu | Khớp dự đoán về lớp, tâm, kích thước và góc xoay | Có cảnh báo hình học |
|---|---:|---:|---:|
| s02f34 | 30 | 30 | 13 |
| s03f57 | 39 | 39 | 12 |
| s05f37 | 43 | 43 | 16 |
| **Tổng** | **112** | **112** | **41** |

Sau khi đối chiếu camera và LiDAR, Codex đã lưu 11, 11 và 9 cuboid trên ba frame theo thứ tự trong bảng. Đọc lại từ CVAT khớp đủ 31 hộp. Ví dụ, cam09 tại s03f57 cho thấy xe buýt phía sau xe thu dữ liệu, mặt trước có nhiều điểm ở khoảng cách 19–22 m. Codex đã thêm cuboid Bus. Tại s05f37, Codex đã thêm chiếc van màu xanh phía trước từ cam03 và cụm điểm ở khoảng 33 m. Các hộp bị che, đặc biệt xe công trình sau hàng cây, còn sai số về kích thước.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 86 | 5 | 0 | 30,8 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

<!-- Chèn ảnh từ d14_142/compare/ sau bước 8. -->

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Codex đã đọc đủ 12 tệp LiDAR (775.994 điểm) và giải mã đủ 84 ảnh từ 7 camera. Hiện chưa có task B hoặc số đo công sửa.

Số đo từ `scripts/pp_prelabel.py --frames d14_142/frames_B.txt --config d14_142/best_config.json --gt d14_142/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Tập A chỉ có 3 frame để chọn cấu hình. Một cấu hình có chi phí thấp trên A vẫn có thể cho chi phí cao hơn trên 12 frame của B.
- Mô hình KITTI dự đoán Car, Pedestrian và Cyclist. Pipeline dùng kích thước để suy ra Truck và Bus nên cần đối chiếu camera để xác nhận lớp.
- Chi phí dùng trọng số 0,3 cho mỗi hộp xóa, 1,0 cho mỗi hộp thêm và 0,5 cho mỗi hộp sửa. Để suy ra thời gian thao tác cần số đo từ một phiên sửa thực tế.

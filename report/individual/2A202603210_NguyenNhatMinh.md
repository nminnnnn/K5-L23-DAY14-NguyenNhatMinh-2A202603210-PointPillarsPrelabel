# Báo cáo Day 14 — Nguyễn Nhật Minh — 2A202603210

- Mã học viên dùng với `--student`: `210`
- `seed_tag` trong `frames_A.txt`: `393590736f`
- Frame tập A: `s02f20`, `s03f47`, `s05f22`.

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tôi nghĩ nên tăng tham số score_thr so với mức mặc định hiện tại là 0.1
- Vì sao: Khi sửa tập A, tôi thấy có quá nhiều box thừa, đặc biệt là các cây lại bị nhận nhầm thành cyclist, các vật xa, có ít điểm point nhưng vẫn bị nhận thành car. Tôi nghĩ dự đoán tăng ngưỡng sẽ loại bớt các box này, giảm số thao tác xóa. Tuy nhiên ngưỡng cần phải phù hợp tại vì nếu quá cao có thể làm mất box của các vật thật

## 2. Tập A: sửa tay và tune

Tập A có 104 box dự đoán ban đầu. Sau khi sửa trên CVAT và xuất `d14_210/ref_A.json`, nhãn tham chiếu có 35 box. Lệnh đo đối chiếu được 34 cặp box, với kết quả cấu hình gốc như sau:

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 70 | 1 | 1 | 22,5 |
| `best_config.json` | | | | |

Chi tiết cấu hình gốc theo frame:

| Frame | Box dự đoán | Box tham chiếu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| `s02f20` | 28 | 13 | 15 | 0 | 0 | 4,5 |
| `s03f47` | 40 | 11 | 30 | 1 | 1 | 10,5 |
| `s05f22` | 36 | 11 | 25 | 0 | 0 | 7,5 |
| **Tổng** | **104** | **35** | **70** | **1** | **1** | **22,5** |

- Tham số đã đổi trong `best_config.json`: [Điền sau sweep].
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): [Điền sau sweep].
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: [Tự nhận xét sau sweep].

## 3. Trước/sau (bước 8)

<!-- Sau khi chạy pp_compare.py, chèn ít nhất một ảnh bằng đường dẫn dạng:
![So sánh trước/sau](../../d14_210/compare/s02f20.jpg)
-->

- `scripts/pp_compare.py` báo giảm (hoặc tăng) bao nhiêu phần trăm công sửa trên tập A: [Điền sau compare].
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: [Tự viết phần đối chiếu sau compare].

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --data "$DataVF" --frames d14_210/frames_B.txt --config d14_210/best_config.json --gt d14_210/ref_B.json`, sau khi sửa đủ 12 frame và xuất nhãn thành công từ CVAT:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: [Điền sau khi hoàn thành tập B].

## 5. Giới hạn

- [Bổ sung ít nhất hai giới hạn phù hợp với bài làm: số frame tune, khác biệt KITTI/VF hoặc giới hạn của công thức chi phí so với thời gian sửa thực tế].

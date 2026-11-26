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
| `best_config.json` | 14 | 8 | 1 | 12,7 |

Chi tiết cấu hình gốc theo frame:

| Frame | Box dự đoán | Box tham chiếu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| `s02f20` | 28 | 13 | 15 | 0 | 0 | 4,5 |
| `s03f47` | 40 | 11 | 30 | 1 | 1 | 10,5 |
| `s05f22` | 36 | 11 | 25 | 0 | 0 | 7,5 |
| **Tổng** | **104** | **35** | **70** | **1** | **1** | **22,5** |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.5`; `min_points` giữ ở `0`.
- Sweep thử 15 cấu hình. Ba cấu hình `score_thr=0.5` với `min_points=0,5,10` cùng đạt chi phí thấp nhất trong lưới thử là `12,7`; file `best_config.json` lưu cấu hình `min_points=0`.
- Kết quả leave-one-out:

```text
s02f20: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.6 (tốt nhất có thể 1.6)
s03f47: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.3 (tốt nhất có thể 7.3)
s05f22: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.8 (tốt nhất có thể 3.8)
```

- Cấu hình được chọn nhất quán trong cả ba lượt leave-one-out: chọn trên hai frame còn lại đều thu được `score_thr=0.5`, `min_points=0`. Chi phí trên frame được giữ lại lần lượt là `1,6`, `7,3` và `3,8`, bằng mức thấp nhất trong lưới thử trên từng frame. Tôi dùng cấu hình này cho tập B vì nó có tổng chi phí thấp nhất trên A và kết quả leave-one-out nhất quán. Tuy nhiên, đây chỉ là bằng chứng trên ba frame; chưa đủ để khẳng định cấu hình tối ưu trên dữ liệu khác hoặc ngoài lưới tham số đã thử.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã tune trên frame s03f47](../../d14_210/compare/s03f47.jpg)

Ảnh trái là cấu hình gốc (`score_thr=0.1`), ảnh phải là cấu hình đã tune (`score_thr=0.5`, `min_points=0`). Box xanh lá là đúng, vàng cần sửa, đỏ là thừa và xanh dương là vật bị sót, đối chiếu với nhãn tham chiếu tôi đã sửa trên CVAT.

Trên 3 frame tập A, `scripts/pp_compare.py` báo chi phí giảm từ **22,5 xuống 12,7**, tương đương khoảng **43,6%** (terminal làm tròn thành **44%**). Số box cần xóa giảm từ **70 xuống 14**, số vật cần thêm tăng từ **1 lên 8**, còn số box cần sửa giữ nguyên ở **1**.

Kết quả trên tập A phù hợp với dự đoán ở mục 1: tăng `score_thr` giúp loại bớt box thừa và giảm chi phí sửa theo công thức của lab. Tuy nhiên, việc tăng ngưỡng cũng lọc mất một số dự đoán của vật thật, đúng với rủi ro tôi đã nêu. Ví dụ, ở frame `s03f47`, số box cần xóa giảm từ 30 xuống 6 nhưng số vật cần thêm tăng từ 1 lên 5; chi phí vẫn giảm từ 10,5 xuống 7,3.

Theo công thức `0,3 × xóa + 1,0 × thêm + 0,5 × sửa`, giảm 56 box cần xóa làm chi phí giảm 16,8, trong khi tăng 7 vật cần thêm làm chi phí tăng 7,0. Tổng chi phí vì vậy giảm 9,8. Đây là mức giảm của chỉ số chi phí trên tập A, chưa phải phần trăm thời gian sửa thực tế và chưa bảo đảm hiệu quả tương tự trên tập B.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --data "$DataVF" --frames d14_210/frames_B.txt --config d14_210/best_config.json --gt d14_210/ref_B.json`, sau khi sửa đủ 12 frame và xuất nhãn thành công từ CVAT:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 39 | 10 | 1 | 22,2 |

File `ref_B.json` có đủ 12 frame, tổng cộng 123 cuboid; cả 123 cuboid đều có tâm trong phạm vi 50 m. Lệnh đo ghi nhận 152 box dự đoán, khớp 113 box tham chiếu, cần xóa 39 box thừa, thêm 10 vật bị sót và sửa 1 box đã ghép. Chi phí theo công thức là `0,3 × 39 + 1,0 × 10 + 0,5 × 1 = 22,2`.

- Phần khó nhất khi sửa tập B là thêm cuboid cho các vật thể bị model bỏ sót. Khác với xóa một box thừa đã có sẵn, việc thêm cần xác định vật chưa được gán nhãn và tạo, căn cuboid theo vật đó. Theo số đo, tập B cần thêm 10 box. Đây là nhận xét về khó khăn khi thao tác của tôi; tôi chưa đo thời gian cho từng loại thao tác.

## 5. Giới hạn

- Tập A chỉ có ba frame. Kết quả leave-one-out nhất quán trên tập nhỏ này chưa bảo đảm cấu hình hoạt động tốt trên mọi cảnh; sweep cũng chỉ thử 15 tổ hợp của hai tham số `score_thr` và `min_points`.
- Model được huấn luyện trên KITTI nên có khác biệt với dữ liệu VF về cảm biến và cảnh quan. Model không có lớp Truck/Bus gốc; lab suy ra các lớp này bằng quy tắc kích thước, vì vậy vẫn cần người kiểm tra lớp và hình dạng hộp.
- Tăng ngưỡng score giúp giảm box thừa nhưng cũng làm tăng vật bị sót trên tập A. Pre-label vẫn cần được rà soát trên từng frame, đặc biệt ở những vùng chưa có box.
- Chi phí `0,3 × xóa + 1,0 × thêm + 0,5 × sửa` là chỉ số theo công thức, chưa phải thời gian sửa thực tế. Mức giảm khoảng 44% được đo trên tập A; chưa có phép so sánh cấu hình gốc và cấu hình đã tune trên B để khẳng định mức giảm tương tự ở tập B.

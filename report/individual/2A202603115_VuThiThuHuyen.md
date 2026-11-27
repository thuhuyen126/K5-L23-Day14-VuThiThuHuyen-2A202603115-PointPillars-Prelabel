# Báo cáo Day 14 — Vũ Thị Thu Huyền — 2A202603115

- Mã học viên dùng với `--student`: `115`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng nhẹ score_thr.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Kết quả hiện tại dự đoán dư nhiều box: cần xóa 50 box nhưng chỉ cần thêm 1. Tôi dự đoán tăng score_thr sẽ loại bớt các box thừa và giảm công sửa; sẽ kiểm chứng bằng sweep.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 50 | 1 | 0 | 16.0 |
| `best_config.json` | 4 | 3 | 0 | 4.2 |

- Tham số đã đổi trong best_config.json: score_thr tăng từ 0.1 lên 0.5; min_points vẫn là 0. Ở score_thr=0.5, cả ba giá trị min_points trong sweep cho cùng chi phí 4.2.
- Kết quả leave-one-out: s02f26 = 1.6 (oracle 1.5); s04f43 = 0.0 (oracle 0.0); s05f06 = 2.6 (oracle 2.6).
- Cấu hình có vẻ ổn định trên 3 frame vì cả ba lượt leave-one-out đều chọn score_thr=0.5, min_points=0 và chi phí gần mức tốt nhất có thể. Tôi chọn cấu hình này vì tổng chi phí giảm từ 16.0 xuống 4.2.

## 3. Trước/sau (bước 8)

![So sánh s02f26](../../d14_115/compare/s02f26.jpg)

- scripts/pp_compare.py báo giảm 74% công sửa trên tập A, từ chi phí 16.0 xuống 4.2.
- Dự đoán ở mục 1 đúng về hướng giảm box thừa: score_thr tăng từ 0.1 lên 0.5, số box cần xóa giảm từ 50 xuống 4. Tuy nhiên, số box cần thêm tăng từ 1 lên 3; số box cần sửa vẫn là 0.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 47 | 5 | 65 | 51.6 |

- Loại thao tác tốn công nhất ở tập B là sửa box (65 box; so với 47 box cần xóa và 5 box cần thêm). Frame cần sửa nhiều nhất là s04f03 với 13 box. Kết quả tổng chưa phân loại công sửa theo lớp Car/Cyclist/Pedestrian.

## 5. Giới hạn

- Cấu hình được tune trên 3 frame tập A; kết quả có thể chưa đại diện cho mọi cảnh trong tập B hoặc dữ liệu khác.
- Model upstream được huấn luyện trên KITTI, bộ lớp không có Truck/Bus; phân loại các xe đó có thể không chính xác.
- Chi phí 51.6 là công thức trọng số cho xóa/thêm/sửa, không phải thời gian annotation thực tế.

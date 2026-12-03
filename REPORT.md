# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`.
- **Bộ test:** 30 ảnh, gồm 61 `car`, 11 `truck`, 2 `pedestrian`.
- **Cách chọn 20 ảnh vòng 0:** dùng `tools/al.py init --seed 42`, chọn cố định 20 ảnh từ pool để tạo tập khởi đầu đa dạng và tái lập được.
- **Quy ước gán nhãn:** dùng ba lớp `car`, `truck`, `pedestrian`; loại box nhỏ hơn 16 px; box sát biên được kéo lại trong ảnh; mapping nhãn thống nhất theo quy ước của đề bài.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.805 | 0.643 | 0.851 | 0.733 | 0.917 | 0.498 | 1.000 |
| round0 | 20 | 0.658 | 0.674 | 0.838 | 0.747 | 0.918 | 0.556 | 0.500 |
| round1 | 35 | 0.831 | 0.663 | 0.878 | 0.756 | 0.942 | 0.550 | 1.000 |
| round2 | 50 | 0.822 | 0.650 | 0.878 | 0.747 | 0.934 | 0.532 | 1.000 |

AP50 dùng IoU 0,50; mAP50 là trung bình AP50 của ba lớp.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 60 / 3 / 0 / 4 / 4 | Các ảnh do model chọn theo độ bất định trong `selections/round1.txt`. |
| round2 | 15 / 15 | 48 / 0 / 0 / 0 / 0 | Các ảnh do model chọn theo độ bất định trong `selections/round2.txt`; pre-label khớp hoàn toàn nhãn đã duyệt. |

## 4. Phân tích

- **So sánh với baseline COCO:** round2 đạt mAP50 0.822, tăng 0.017 so với baseline 0.805. AP50 `car` tăng từ 0.917 lên 0.934; `truck` tăng từ 0.498 lên 0.532; `pedestrian` giữ ở 1.000.
- Lớp cải thiện rõ nhất là `truck` theo AP50 tuyệt đối (+0.034), nhưng vẫn là lớp kém nhất do ít mẫu và hình dạng/che khuất đa dạng. `pedestrian` có AP50 cao nhưng chỉ có 2 box test nên kết luận còn hạn chế.
- **Lỗi theo ID ảnh:** xem các cột `fn` và `fp` trong `results/round2/metrics.json` và dự đoán chi tiết trong `results/round2/test_predictions.csv`; round2 còn FN ở `car` (3) và `truck` (6), FP ở cả ba lớp.
- Ảnh vòng 0 được chọn cố định bằng seed; ảnh round1 và round2 do model chọn theo độ bất định, nên tập sau tập trung hơn vào các trường hợp khó và có pre-label để người duyệt kiểm tra.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi hình có thể không đại diện cho toàn bộ điều kiện triển khai; đặc biệt số mẫu `pedestrian` rất ít.
- Dừng ở round2 vì đã hoàn thành ba phase huấn luyện theo quy trình và round2 đạt mAP50 0.822. Nếu có thêm hai giờ, sẽ kiểm tra các FN/FP theo từng ID, bổ sung nhãn cho `truck` và chạy thêm một vòng để đánh giá độ ổn định.

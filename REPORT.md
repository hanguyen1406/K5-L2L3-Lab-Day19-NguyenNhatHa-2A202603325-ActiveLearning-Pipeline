# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`, dùng thống nhất cho baseline và các vòng train.
- **Số ảnh test và số box theo từng lớp:** 30 ảnh; 76 `car`, 6 `truck`, 7 `pedestrian` (tổng 89 box).
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** Tạo danh sách bằng `py tools/al.py init --seed 42`. Công cụ phân bổ lựa chọn qua các đoạn ghi; danh sách nằm trong `selections/round0.txt`.
- **Quy ước tôi tự thêm khi gán nhãn:** N/A — chưa ghi nhận quy ước bổ sung ngoài [hướng dẫn gán nhãn](docs/GUIDELINE.md).

## 2. Kết quả từng phase

Dữ liệu lấy từ `results/summary.md`; các chỉ số được làm tròn đến 3 chữ số thập phân. Các phase dùng chung bộ test 30 ảnh.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.742 | 0.776 | 0.854 | 0.813 | 0.897 | 0.474 | 0.855 |
| round0 | 20 | 0.773 | 0.844 | 0.730 | 0.783 | 0.926 | 0.549 | 0.845 |
| round1 | 35 | 0.766 | 0.824 | 0.843 | 0.833 | 0.908 | 0.564 | 0.827 |
| round2 | 50 | 0.808 | 0.860 | 0.899 | 0.879 | 0.952 | 0.537 | 0.937 |

Từ baseline đến round2, mAP50 tăng 0.066. AP50 tăng ở car (0.897 → 0.952) và pedestrian (0.855 → 0.937); truck giảm nhẹ so với round1 (0.564 → 0.537), dù vẫn cao hơn baseline (0.474). Round2 có mAP50, precision, recall và F1 cao nhất trong các phase đã chạy.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round0 | 20/20 | N/A — gán từ đầu, không có pre-label; nhãn có 34 box: 26 car, 5 truck, 3 pedestrian | N/A — danh sách vòng 0 được khởi tạo bằng seed, chưa dùng điểm bất định |
| round1 | 15/15 | 59 / 0 / 0 / 0 / 1 | `d19_271.jpg` (0.9326), `d19_243.jpg` (0.9243), `d19_127.jpg` (0.8878); đây là các ảnh có điểm bất định cao trong danh sách model chọn |
| round2 | 15/15 | 45 / 1 / 0 / 0 / 2 | `d19_129.jpg` (0.8318), `d19_207.jpg` (0.7476), `d19_117.jpg` (0.7047); đây là các ảnh có điểm bất định cao trong danh sách model chọn |

Các số box giữ/chỉnh/đổi lớp/thêm/xóa lấy từ `labels/roundN.edits.json`. Model đã sinh danh sách round3, nhưng round3 chưa được gán nhãn hoặc train; bài làm hiện dừng ở round2.

## 4. Phân tích

- **So sánh model sau train với baseline COCO:** round2 tăng mAP50 từ 0.742 lên 0.808. AP50 car tăng 0.055, pedestrian tăng 0.082; truck tăng 0.063 so với baseline nhưng giảm 0.027 so với round1. Recall tổng tăng từ 0.854 lên 0.899. Đây là cải thiện trên bộ test cố định này, không đảm bảo kết quả tương tự trên dữ liệu khác.
- **Lớp cải thiện nhiều nhất và lớp kém nhất:** Pedestrian tăng AP50 nhiều nhất từ baseline đến round2 (+0.082); truck có AP50 thấp nhất ở round2 (0.537), đồng thời giảm so với round1. Round2 nhận diện pedestrian tốt hơn round1 (AP50 0.827 → 0.937; recall 0.143 → 0.714), nhưng còn bỏ sót 2/7 box test theo `metrics.json`. Cần thận trọng vì test chỉ có 7 pedestrian.
- **Lỗi theo ID ảnh:** Trong round2, model bỏ sót một xe ở `d19_035.jpg`; ảnh có xe nhỏ ở xa nên kích thước/độ xa có thể là yếu tố. Ở `d19_024.jpg`, model dự đoán thêm một box `car` chồng lên vùng xe tải đã có dự đoán `truck`; đây có thể là nhầm lớp hoặc box trùng. Hai trường hợp được xác định từ nhãn test đối chiếu `results/round2/test_predictions.csv`; nguyên nhân là giả thuyết cần kiểm tra trực quan.
- **Ảnh model chọn khác gì so với vòng 0:** Vòng 0 dùng danh sách tạo bằng seed 42, còn round1/round2 được model chọn theo điểm bất định từ các ảnh chưa gán. Ví dụ round1 có các ảnh điểm cao `d19_271.jpg`, `d19_243.jpg`, `d19_127.jpg`; round2 có `d19_129.jpg`, `d19_207.jpg`, `d19_117.jpg`. Chưa kết luận được khác biệt về nội dung cảnh nếu không phân loại và so sánh trực quan từng nhóm.

## 5. Giới hạn

- Bộ test gồm 30 ảnh từ ba đoạn ghi; ảnh trong cùng đoạn có thể tương tự nhau, và số box của truck (6) cùng pedestrian (7) ít. Vì vậy, kết quả có thể dao động và không đủ để khẳng định model tổng quát tốt trên mọi điều kiện đường sá, thời tiết hay góc nhìn.
- Tôi dừng ở round2, đã train và có kết quả cho baseline, round0, round1, round2. Nếu có thêm hai giờ, tôi sẽ soát danh sách round3 do model chọn, hoàn thành gán nhãn và train nếu còn thời gian; sau đó kiểm tra các lỗi truck/pedestrian và cập nhật so sánh trên cùng test. Round3 là vòng tự chọn, không bắt buộc.

# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`, dùng cùng weight cho baseline và round0.
- **Số ảnh test và số box theo từng lớp:** 30 ảnh; 76 `car`, 6 `truck`, 7 `pedestrian` (tổng 89 box).
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** Tạo danh sách bằng `py tools/al.py init --seed 42`. Công cụ phân bổ lựa chọn qua các đoạn ghi; mục đích là bắt đầu với dữ liệu đa dạng. Danh sách nằm trong `selections/round0.txt`.
- **Quy ước tôi tự thêm khi gán nhãn:** N/A — hiện chưa ghi nhận quy ước bổ sung ngoài [hướng dẫn gán nhãn](docs/GUIDELINE.md).

## 2. Kết quả từng phase

Dữ liệu lấy từ `results/summary.md`; các chỉ số dưới đây được làm tròn đến 3 chữ số thập phân.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.742 | 0.776 | 0.854 | 0.813 | 0.897 | 0.474 | 0.855 |
| round0 | 20 | 0.773 | 0.844 | 0.730 | 0.783 | 0.926 | 0.549 | 0.845 |

Baseline và round0 được đo trên cùng 30 ảnh test. `mAP50` tăng 0.031; AP50 của car tăng 0.029, truck tăng 0.074, còn pedestrian giảm 0.010. Precision tăng nhưng recall và F1 giảm, nên round0 chưa cải thiện đồng đều.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round0 | 20/20 | N/A — gán từ đầu, không có pre-label để thống kê chỉnh sửa; có 34 box: 26 car, 5 truck, 3 pedestrian | N/A — vòng 0 được khởi tạo bằng seed, chưa dùng điểm bất định của model |
| round1 | 0/15 — chưa gán nhãn | N/A — chưa import nhãn | `d19_271.jpg` (0.9326), `d19_243.jpg` (0.9243), `d19_127.jpg` (0.8878); model xếp các ảnh này có độ bất định cao |
| round2 | N/A — chưa có danh sách chọn | N/A — chưa chạy round1 | N/A — chưa có kết quả round1 |

Tại thời điểm viết báo cáo, round1 và round2 còn dang dở. Sau khi gán round1, cập nhật số ảnh đã duyệt và số box chỉnh sửa từ `labels/round1.edits.json`; làm tương tự cho round2 nếu hoàn thành.

## 4. Phân tích

- **So sánh model sau train với baseline COCO:** round0 tăng mAP50 từ 0.742 lên 0.773. AP50 tăng ở car (0.897 → 0.926) và truck (0.474 → 0.549), nhưng giảm nhẹ ở pedestrian (0.855 → 0.845). Recall tổng giảm từ 0.854 xuống 0.730; do đó kết quả bước đầu chưa cho thấy cải thiện nhất quán.
- **Lớp cải thiện và lớp còn yếu:** truck tăng AP50 nhiều nhất (+0.074), nhưng vẫn có AP50 thấp nhất ở round0 (0.549). Car có AP50 cao nhất ở round0 (0.926). Pedestrian có recall giảm từ 0.714 xuống 0.286, nên cần thêm dữ liệu và kiểm tra lỗi trước khi kết luận nguyên nhân.
- **Ví dụ lỗi theo ID ảnh:** round0 bỏ sót xe ở `d19_035.jpg`; đây là xe nhỏ và ở xa, nên kích thước/độ xa có thể là nguyên nhân. Ở `d19_024.jpg`, dự đoán round0 có box `car` thừa chồng vùng xe tải; có thể model nhầm lớp hoặc tạo box trùng. Đây là giả thuyết cần đối chiếu với `results/round0/preview.jpg` và `test_predictions.csv`.
- **Ảnh model chọn so với vòng 0:** vòng 0 được tạo bằng seed 42, phân bổ qua các đoạn ghi; round1 lấy 15 ảnh chưa gán có điểm bất định cao theo model. Ví dụ các ảnh có điểm cao nhất là `d19_271.jpg`, `d19_243.jpg` và `d19_127.jpg`. Chưa thể so sánh nội dung cảnh giữa hai nhóm nếu chưa xem và ghi chú từng ảnh.

## 5. Giới hạn

- Bộ test gồm 30 ảnh lấy từ ba đoạn ghi, nên các ảnh có thể tương tự nhau và không đại diện cho mọi điều kiện đường sá, thời tiết hay góc nhìn. Kết quả phù hợp để so sánh các phase trên bộ test cố định này, không đủ để khẳng định model tổng quát tốt trên mọi dữ liệu.
- Tại thời điểm viết báo cáo, mới có baseline và round0; chưa dừng bài, round1 và round2 còn chờ gán nhãn/huấn luyện. Nếu có thêm hai giờ, tôi sẽ hoàn thành round1 và round2 với cùng cấu hình, kiểm tra nhãn gợi ý và lỗi theo lớp, rồi cập nhật bảng so sánh. Chỉ giữ kết luận dựa trên số liệu và các ảnh đã kiểm tra.

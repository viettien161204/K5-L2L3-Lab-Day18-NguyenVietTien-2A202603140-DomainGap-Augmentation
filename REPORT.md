# Báo cáo Day 18

Mã số: 2A202603140
Link fork GitHub: https://github.com/viettien161204/K5-L2L3-Lab-Day18-NguyenVietTien-2A202603140-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab (T4 GPU)

## 1. Dữ liệu và rà nhãn

Khi rà lại nhãn gán sẵn bằng công cụ offline và chạy lệnh labels, tập test_real (24 ảnh) có 99 car và 35 person (giữ nguyên 123, chỉnh 6, thêm 5, xóa 14 so với nhãn YOLO26x gán sẵn). Tập real_train (30 ảnh) có 136 car và 14 person (giữ nguyên 139, chỉnh 4, thêm 7, xóa 34).

Lỗi hay gặp nhất ở nhãn gán sẵn là nhận nhầm người đang đi xe máy hoặc xe đạp thành person, gán nhầm xe buýt thành car và bỏ sót khá nhiều xe ở xa hoặc bị che khuất. Ca khó quyết định nhất là các hàng xe đỗ sát nhau ở phía xa hoặc bị che nhiều như trong ảnh r028.jpg, r020.jpg và r019.jpg, hay người đi bộ đứng dưới bóng cây trong ảnh r045.jpg. Mình phải zoom lên để ước lượng xem vật thể có lớn hơn ngưỡng 12x12 pixel không rồi mới vẽ lại box ôm sát phần nhìn thấy.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 52.6

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 56.0 | 66.6 | 45.4 | 86.8 |
| synth_only | 47.4 | 55.8 | 39.0 | 100.0 |

Model synth_only đạt 100.0 AP50 trên tập test_synth nhưng tụt xuống còn 47.4 AP50 khi đánh giá trên test_real, tức là domain gap lên đến 52.6 điểm. Nhìn ảnh results/synth_only_misses.jpg ở hai khung r028.jpg và r020.jpg có thể thấy model bỏ sót rất nhiều xe ở xa, xe bị khuất một phần và người đi bộ nhỏ trên vỉa hè. Nguyên nhân là ảnh từ simulator CARLA có bề mặt sạch, ánh sáng đều và ít vật cản, còn ảnh đường phố thật có bóng râm cây cối, phản chiếu kính lái và nhiều xe cộ chồng lên nhau.

## 3. Quá trình thử nghiệm

Cả bốn lượt thử nghiệm đều lấy ngẫu nhiên từ 448 ảnh mô phỏng trong data/images/synth (không dùng file lọc synth_exclude) rồi trộn với 30 ảnh real_train.

Lượt thu1 trộn 30 ảnh thật với 200 ảnh synth (400 bước) với giả thuyết rằng bổ sung ảnh từ simulator sẽ giúp model thấy thêm nhiều góc xe và người hơn. Kết quả AP50 thật tăng từ 56.0 lên 66.9 (car 70.1, person 63.8). Thấy có hiệu quả nên ở lượt thu2 mình giảm lượng ảnh synth xuống còn 100 để kiểm tra xem giảm bớt ảnh mô phỏng có giúp đỡ bị lệch domain hơn không, nhưng AP50 thật lại giảm xuống 62.0 (person tụt còn 52.6) do thiếu mẫu người đi bộ.

Vì vậy ở lượt thu3 mình giữ lại mức 200 ảnh synth như thu1 và thêm augmentation đơn giản là lật ngang (fliplr 0.5) cùng đổi độ sáng (hsv_v 0.3). Giả thuyết là hai phép biến đổi này giúp model không học thuộc hướng đi và độ sáng cố định. Kết quả AP50 thật tăng lên 68.2 (car đạt 76.2, Recall tăng lên 63.4). Soát ảnh results/thu3_batch.jpg thấy các box vẫn khớp sát xe và người sau khi lật và đổi sáng. Sang lượt thu4, mình thử augmentation nâng cao với real 2 (60 lượt ảnh thật), 200 ảnh synth và tạo thêm 200 ảnh offline bằng cách đổi màu FDA theo ảnh train thật, dán thêm vật thể nhỏ (paste_car 2, paste_person 2) kèm mosaic 0.5 và tăng lên 600 bước. Tuy nhiên AP50 thật chỉ đạt 65.5. Kiểm tra ảnh results/thu4_augmented.jpg mới thấy rõ lý do: áp FDA lên các ảnh CARLA ban đêm tạo ra vệt lóa sáng rất gắt trên mặt đường, còn vật thể dán thêm đôi khi nằm đè lên xe buýt hoặc lan can nên làm nhiễu lúc train.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 56.0 | 66.6 | 45.4 | 53.0 | 78.9 | 86.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 47.4 | 55.8 | 39.0 | 38.1 | 92.7 | 100.0 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 68.2 | 76.2 | 60.3 | 63.4 | 81.7 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 66.9 | 70.1 | 63.8 | 59.0 | 77.5 | 100.0 |
| thu4 | 60+200+200 | 600 | 480 | 10 | 65.5 | 71.3 | 59.6 | 60.4 | 81.8 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 62.0 | 71.4 | 52.6 | 59.7 | 82.5 | 99.8 |

Dựa trên kết quả đo được, mình chọn cấu hình thu3 (trộn 30 ảnh thật với 200 ảnh synth và dùng fliplr 0.5, hsv_v 0.3). Cấu hình này đạt 68.2 AP50 trên test_real, cao hơn 12.2 điểm AP50 so với baseline real_only (56.0) và cao hơn 20.8 điểm so với synth_only (47.4).

Giới hạn của đánh giá này là cả quá trình thử nghiệm đều so sánh lặp đi lặp lại trên cùng một tập test_real chỉ có 24 ảnh. Với kích thước tập test nhỏ như vậy, chênh lệch vài điểm AP50 có thể bị ảnh hưởng bởi seed chọn ảnh synth hoặc có nguy cơ chọn trúng cấu hình hợp với riêng 24 ảnh này hơn là tổng quát tốt trên tập chấm riêng.

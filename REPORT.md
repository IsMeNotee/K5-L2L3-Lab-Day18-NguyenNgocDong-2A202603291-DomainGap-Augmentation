# Báo cáo Day 18


Mã số: 2A202603291
Link fork GitHub: https://github.com/IsMeNotee/K5-L2L3-Lab-Day18-NguyenNgocDong-2A202603291-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Bản clone trên Windows, CPU Intel Core i5-7200U

## 1. Dữ liệu và rà nhãn

Sau lượt xem ban đầu của người làm bài, Codex hỗ trợ xem lại ảnh và xuất nhãn. Trên 24 ảnh test, công cụ `labels` đếm 139 khung giữ nguyên, 0 chỉnh, 0 thêm và 4 xóa. Trên 30 ảnh train, công cụ đếm 149 khung giữ nguyên, 0 chỉnh, 2 thêm và 28 xóa. Hai bộ sau khi rà có lần lượt 109 `car` và 30 `person`, cùng 138 `car` và 13 `person`.

Ở `r019` và `r047`, nhãn dự đoán khoanh nhầm nắp ca-pô của xe gắn camera. Ở `r031`, khung người nằm trên người đang đi xe đạp nên đã được bỏ. Trường hợp `r058` khó hơn vì người ở cụm bên phải bị che và ảnh nhỏ. Sau khi phóng to, giữ khung ở phần thân dưới đã được khoanh và bổ sung khung cho hai người có phần nhìn thấy riêng biệt.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 65.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 48.0 | 61.2 | 34.9 | 79.5 |
| synth_only | 33.9 | 45.7 | 22.1 | 99.8 |

Trong `results/synth_only_misses.jpg`, ảnh `r028` có một `person` bị bỏ sót, với khung chuẩn khoảng 14 × 29 pixel. Vật thể nằm bên trái, gần dãy xe đỗ và trong bóng cây. Tệp dự đoán trên ảnh này không có khung `person` ở ngưỡng xuất 0,01. Bộ ảnh thật có chênh lệch phơi sáng trong cùng khung hình, chẳng hạn vùng bóng cây và vùng trời sáng. Ảnh CARLA có bề mặt và nguồn sáng được dựng bằng simulator, nên bộ huấn luyện mô phỏng có thể khác ảnh camera ngay cả khi cùng là cảnh đường phố. `synth_only` tiếp tục từ checkpoint sau epoch 7 và chạy lại epoch 8 trước khi đo.

## 3. Quá trình thử nghiệm

Các lượt trộn dùng 30 ảnh thật và lọc `night=0`, còn 224 ảnh mô phỏng ban ngày. Giữ seed 0, kích thước 480 và mục tiêu 400 bước, nên bộ 100 ảnh mô phỏng là tập con của bộ 200 theo thứ tự lấy mẫu cố định. Hai baseline dùng nguyên cấu hình lớp cung cấp.

- `mix_200` thử giả thuyết thêm dữ liệu mô phỏng ban ngày cải thiện AP50 ảnh thật. Kết quả là 53.6, tăng 5.6 điểm so với `real_only`. Lượt sau giảm lượng mô phỏng để khảo sát ảnh hưởng của tỷ lệ trộn.
- `mix_100` giữ 30 ảnh thật và giảm từ 200 xuống 100 ảnh mô phỏng. AP50 thật là 55.3, tăng 1.7 điểm so với `mix_200`. Đây là mốc cùng lượng dữ liệu để đo augmentation.
- `mix_100_flip` thêm lật ngang xác suất 0,5 để tăng đa dạng vị trí tương đối của vật thể. AP50 thật là 54.2, giảm 1.1 điểm so với `mix_100`. Cấu hình tiếp theo giữ lật ngang và thêm mosaic.
- `mix_100_flip_mosaic` thêm mosaic xác suất 0,5 để đưa các vật thể ở nhiều tỷ lệ vào cùng ảnh. AP50 thật là 62.2, tăng 8.0 điểm so với lượt chỉ lật ngang. Soát khung và bố cục trong `results/mix_100_flip_batch.jpg` và `results/mix_100_flip_mosaic_batch.jpg`.

Trong `mix_100_flip_batch.jpg`, chữ CARLA trên xe buýt ở `train-s-03-0015.jpg` bị lật, còn khung người và ô tô đi cùng vị trí đã biến đổi. Trong ô mosaic mang tên `r046.jpg`, các mảnh cảnh có đường ghép thấy rõ. Khung vẫn bao quanh xe tối ở giữa, còn vùng biên cho thấy một số cảnh bị cắt. Đây là khác biệt có thể quan sát trực tiếp giữa hai lượt, cùng với thay đổi AP50 theo lớp trong bảng dưới.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 48.0 | 61.2 | 34.9 | 50.4 | 70.0 | 79.5 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 33.9 | 45.7 | 22.1 | 30.2 | 93.3 | 99.8 |
| mix_100_flip_mosaic | 30+100+0 | 400 | 480 | 10 | 62.2 | 69.6 | 54.8 | 56.8 | 79.8 | 99.8 |
| mix_100 | 30+100+0 | 400 | 480 | 10 | 55.3 | 65.3 | 45.3 | 51.1 | 83.5 | 99.8 |
| mix_100_flip | 30+100+0 | 400 | 480 | 10 | 54.2 | 71.9 | 36.4 | 52.5 | 80.2 | 99.8 |
| mix_200 | 30+200+0 | 400 | 480 | 10 | 53.6 | 68.9 | 38.2 | 54.7 | 76.0 | 99.7 |

Chọn `mix_100_flip_mosaic` theo AP50 trên 24 ảnh thật. Cấu hình đạt 62.2 AP50 thật và tăng 14.2 điểm so với `real_only`. Cùng 24 ảnh được dùng để so và chọn cấu hình, nên số đo có thể ưu ái cấu hình hợp với chính nhóm ảnh này. Một tập thật độc lập và thêm seed sẽ cho thấy mức cải thiện có lặp lại hay không.

Bản báo cáo và các lượt chạy này có hỗ trợ của Codex. Bảng và các độ chênh lấy từ kết quả huấn luyện đã lưu.

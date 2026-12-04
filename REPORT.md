# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`, pretrained COCO. Các vòng dùng cùng cấu hình: 50 epoch, ảnh 640, batch 8, `freeze=23`, AdamW, `lr0=0.001`, seed 19.
- **Bộ test:** 30 ảnh, 103 box gồm 87 `car`, 6 `truck`, 10 `pedestrian`. Test được chốt trước khi train và giữ cố định. Mã SHA-256 trong các kết quả là `51c5ae8d0745b89f846a08127f3b63086f428000c272f1d4a9647da2aa5e31b2`.
- **Cách chọn 20 ảnh vòng 0 và lý do:** dùng `py tools/al.py init --seed 42` và danh sách sinh ra trong `selections/round0.txt`. Công cụ xáo trộn ảnh trong từng đoạn ghi, lấy luân phiên giữa các đoạn và giữ khoảng cách ít nhất 3 giây giữa các ảnh cùng đoạn. Cách này tạo tập khởi đầu trải đều giữa các đoạn và hạn chế ảnh liên tiếp quá giống nhau khi chưa có model riêng để chấm bất định.
- **Gán nhãn:** dùng CVAT với ba lớp car, truck, pedestrian, xuất XML và import bằng công cụ của bài. Box ôm phần nhìn thấy và cao ít nhất 16 px trên ảnh gốc 480 × 300. Các box dưới ngưỡng đã được rà soát trước khi import thành công.
- **Quy ước tự thêm:** N/A — chưa có quy ước bổ sung được ghi nhận ngoài `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

Bảng lấy từ `results/summary.md`. AP50 dùng ngưỡng IoU 0,50; mAP50 là trung bình AP50 của ba lớp có nhãn test. Precision, Recall và F1 được đo tại confidence 0,25; AP50 còn sử dụng dự đoán dưới ngưỡng này.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.757 | 0.867 | 0.825 | 0.846 | 0.900 | 0.425 | 0.945 |
| round0 | 20 | 0.904 | 0.912 | 0.806 | 0.856 | 0.963 | 0.844 | 0.906 |
| round1 | 35 | 0.881 | 0.877 | 0.903 | 0.890 | 0.963 | 0.704 | 0.977 |
| round2 | 50 | 0.847 | 0.854 | 0.854 | 0.854 | 0.932 | 0.631 | 0.977 |

Số box bổ sung ở round0/round1/round2 lần lượt là 51/68/45. Bộ train cuối có 50 ảnh, 140 box car, 16 box truck và 8 box pedestrian.

## 3. Từng vòng active learning

Thống kê sửa nhãn lấy từ `labels/round1.edits.json` và `labels/round2.edits.json`; điểm bất định lấy từ `scores.csv` của vòng trước.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 64 / 1 / 0 / 3 / 7 | `d19_167.jpg`: bất định 0,9548, có 5 box tại confidence ≥ 0,05. Điểm gần 1 cho thấy các box đóng góp vào điểm ảnh có confidence gần 0,5, model chưa chắc chắn về các phát hiện này. |
| round2 | 15/15 | 39 / 1 / 0 / 5 / 7 | `d19_088.jpg`: bất định 0,8156, có 7 box tại confidence ≥ 0,05. Có nhiều dự đoán và mức bất định cao; điểm số chưa đủ để xác định nguyên nhân thị giác cụ thể. |

Round1 bổ sung 58 car, 6 truck, 4 pedestrian; round2 bổ sung 42 car, 3 truck và không có pedestrian. Việc phải thêm 3 rồi 5 box, đồng thời xóa 7 box ở mỗi vòng cho thấy prelabel vẫn cần được kiểm tra đầy đủ. Không suy ra che khuất hay thiếu sáng chỉ từ điểm bất định; các nguyên nhân đó cần đối chiếu trực tiếp với ảnh.

## 4. Phân tích

**So sánh với baseline COCO:** round2 đạt mAP50 84,67%, cao hơn baseline 75,69% khoảng 8,98 điểm phần trăm. AP50 car tăng từ 90,01% lên 93,19%; truck từ 42,51% lên 63,11%; pedestrian từ 94,55% lên 97,69%. Cả ba lớp đều có AP50 cuối cao hơn baseline, trong đó truck tăng nhiều nhất, khoảng 20,60 điểm phần trăm.

**Lớp cải thiện nhiều nhất và lớp còn yếu:** truck tăng nhiều nhất nhưng vẫn có AP50 thấp nhất ở round2. Tại confidence 0,25, lớp này có TP=5, FP=10, FN=1, precision chỉ 0,333. Test chỉ có 6 truck; tập train cuối có 16 box truck, ít hơn nhiều so với 140 car. Ít mẫu và nhầm lẫn car/truck là các giả thuyết phù hợp với số liệu, chưa phải kết luận về nguyên nhân duy nhất. AP50 pedestrian cao cũng cần đọc cùng recall 0,70 ở ngưỡng 0,25: AP50 cao không có nghĩa là không bỏ sót người.

**Diễn biến qua các vòng:** mAP50 cao nhất ở round0 (90,44%), sau đó giảm còn 88,13% và 84,67%. Từ round0 đến round2, AP50 truck giảm khoảng 21,29 điểm phần trăm, car giảm 3,13 điểm, pedestrian tăng 7,11 điểm. F1 cao nhất ở round1 (0,890). Các chỉ số phản ánh các khía cạnh khác nhau nên không nhất thiết cùng tăng. Dữ liệu được chọn theo bất định không bảo đảm cân bằng lớp; riêng round2 không có box pedestrian mới. Phân bố mẫu, tập train nhỏ và sai khác gán nhãn có thể ảnh hưởng kết quả. Đây là giả thuyết, chưa được kiểm chứng bằng đối chứng hoặc nhiều seed.

**Lỗi theo ID ảnh, đối chiếu nhãn test và CSV dự đoán round2:**

- Bỏ sót ở `d19_035.jpg`: nhãn car có tọa độ `(185,1; 149,2; 204,5; 165,2)`, kích thước khoảng 19,4 × 16 px. Khi ghép dự đoán cùng lớp tại IoU ≥ 0,50, box này không có dự đoán khớp. Giả thuyết là vật rất nhỏ, đúng ngưỡng chiều cao tối thiểu nên khó phát hiện. CSV chỉ chứa confidence ≥ 0,25, vì vậy không loại trừ dự đoán confidence thấp hơn.
- Nhận nhầm lớp ở `d19_037.jpg`: nhãn test là car tại `(156; 124; 405; 211)`, nhưng model dự đoán truck với confidence 0,831 tại `(156,9; 122,8; 405; 211,6)`. Hai box gần trùng vị trí nhưng khác lớp, gây FP cho truck và FN cho car. Giả thuyết là model chưa phân biệt tốt đặc trưng giữa hai lớp trong trường hợp này; cần xem ảnh và quy ước lớp để xác định sâu hơn.

**Ảnh model chọn khác vòng 0:** vòng 0 lấy mẫu ngẫu nhiên có seed và trải đều đoạn ghi, chưa dựa vào độ khó của model. Các vòng sau ưu tiên điểm bất định cao, đồng thời lọc khoảng cách thời gian và ảnh gần trùng. Các ảnh như `d19_167.jpg` và `d19_088.jpg` được ưu tiên theo dự đoán của model. Chiến lược này không bảo đảm có đủ cả ba lớp mỗi vòng hoặc điểm test luôn tăng.

## 5. Giới hạn

Test chỉ có 30 ảnh từ ba đoạn ghi, cùng bối cảnh giao thông và có thể có tương quan giữa các khung hình. Chưa thể suy rộng cho địa điểm, thời tiết, camera hay góc nhìn khác. Ít nhãn truck và pedestrian khiến AP từng lớp nhạy với một vài trường hợp. Chỉ chạy một seed nên chưa đo độ biến thiên giữa các lần train. Chưa có đối chứng chọn ngẫu nhiên cùng ngân sách gán nhãn để xác nhận lợi ích riêng của active learning.

Bài dừng ở round2, hoàn thành hai vòng active learning bắt buộc với 50 ảnh train. `models/final.pt` là bản sao model round2, tức vòng cuối đã train và nhập kết quả. Không chọn lại model bằng điểm test. Các tệp lựa chọn và prelabel round3 được giữ lại nhưng chưa gán nhãn hoặc train vòng 3.

Nếu có thêm hai giờ, hướng tiếp tục là rà soát nhãn các trường hợp car/truck khó trong dữ liệu train, kiểm tra vật nhỏ và lớp ít mẫu, sau đó thực hiện round3 với danh sách model đã chọn nếu còn đủ thời gian. Thử nghiệm bổ sung sẽ được lưu riêng; dùng validation tách từ pool cho quyết định cấu hình, giữ nguyên test đã chốt và báo cáo cả kết quả tăng lẫn giảm.
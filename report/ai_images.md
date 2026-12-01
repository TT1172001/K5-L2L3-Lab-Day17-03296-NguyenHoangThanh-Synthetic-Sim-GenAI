# Báo cáo ảnh sinh bằng AI

## Model, công cụ và số lượng

- **Model** Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy trên Google Colab bằng thư viện Diffusers theo [GUIDE.md](../GUIDE.md).
- **Số ảnh sinh** 25 ảnh, mỗi nhóm 5 ảnh. **Số ảnh giữ lại** 25 ảnh PNG, kích thước 768×432. **Số ảnh loại** 0.
- **Nhãn** 301 bounding box trong [boxes.xml](../ai_images/boxes.xml), gồm 111 `person`, 187 `car` và 3 `bus`. Có 218 box được đánh dấu `occluded`.

## Prompt đã dùng và kết quả theo nhóm

| Nhóm | Prompt đã dùng | Ảnh giữ | `person` | `car` | `bus` |
|---|---|---:|---:|---:|---:|
| G1 · Trẻ em xuất hiện sau xe buýt | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | 5 | 10 | 8 | 1 |
| G2 · Đêm mưa, người băng qua đường | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | 5 | 0 | 4 | 0 |
| G3 · Ngõ hẹp ban ngày | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | 5 | 20 | 0 | 0 |
| G4 · Sương mù hoặc ngược sáng | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | 5 | 0 | 5 | 1 |
| G5 · Giờ tan tầm đông đúc | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | 5 | 81 | 170 | 1 |
| **Tổng** | | **25** | **111** | **187** | **3** |

## Lỗi thường gặp và mức độ bám kịch bản

- **G1:** Bối cảnh đường dân cư khá rõ, nhưng quan hệ che khuất giữa trẻ và xe buýt thể hiện chưa tốt. Trong `g1_03.png`, trẻ ở mép ảnh đang đi xe đạp. Trong `g1_05.png`, hai trẻ ở cạnh ô tô con và không có xe buýt che tầm nhìn.
- **G2:** Mưa, mặt đường ướt và ánh đèn phản xạ dễ nhận ra. `g2_03.png` bị nhòe mạnh qua lớp nước, còn `g2_04.png` có góc máy rất thấp, gần sát mặt đường. Cả nhóm không có box `person`, nên thiếu mẫu người băng qua đường đủ rõ để dùng cho lớp này.
- **G3:** Hẻm hẹp, nhà sát đường, mái bạt và xe hai bánh tạo bối cảnh phù hợp. Các xe đỗ nhìn rõ chủ yếu là xe hai bánh. Chẳng hạn, `g3_02.png` có người đi xe máy, nên gán `person` cho người theo quy ước của bài. Cả nhóm không có box `car` hay `bus`.
- **G4:** Sương làm giảm tương phản ở xa. `g4_04.png` có xe buýt rõ, còn `g4_05.png` chủ yếu thấy ô tô và đèn hậu. Cả nhóm thiếu người đứng ven đường đủ rõ để gán nhãn.
- **G5:** Mật độ giao thông cao, nhưng nhiều xe và người chồng lấn. Ở `g5_01.png`, góc nhìn cao hơn góc camera gắn trên xe. Ở `g5_04.png` và `g5_05.png`, nhiều đối tượng ở xa quá nhỏ, biên xe khó tách và chữ trên biển hiệu bị méo. Nhóm này chiếm 252 trong 301 box của cả lô.

## So sánh với CARLA

- **Điểm mạnh của ảnh AI** — Bối cảnh đa dạng hơn, có ngõ dân cư Việt Nam, nhiều xe hai bánh, giao thông giờ cao điểm, sương dày và mặt đường phản xạ mạnh dưới mưa. Đây là những biến thể ít gặp trong 30 ảnh CARLA được đánh giá. [Báo cáo CARLA](carla_review.md)
- **Điểm yếu của ảnh AI** — Model dễ bỏ sót tác nhân hoặc tạo sai quan hệ không gian trong prompt, đặc biệt với cảnh trẻ bước ra từ sau xe buýt. Góc máy, hình học xe và mức nhòe thay đổi giữa các ảnh. Box được gán thủ công theo phần nhìn thấy nên khó nhất khi đối tượng quá nhỏ hoặc lẫn với vùng phản sáng. Lô ảnh AI hiện có 3 box `bus`, vì vậy độ phủ lớp xe buýt còn thấp.
- **Điểm mạnh của CARLA** — Kịch bản tái hiện nhất quán xe buýt chắn ngang và người đi bộ chính trong 30/30 ảnh. Nhãn mô phỏng có box, mask theo từng đối tượng và chỉ số visibility. Cả lô vẫn thiếu pha người mới ló khỏi xe, và mưa rơi khó nhận ra trong nhiều ảnh. [Định dạng nhãn CARLA](../labels_carla/README.md) · [Báo cáo CARLA](carla_review.md)

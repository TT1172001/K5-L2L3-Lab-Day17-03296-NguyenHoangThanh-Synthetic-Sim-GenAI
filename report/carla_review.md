# Report review lô ảnh CARLA

Đánh giá 30 ảnh RGB 960×540 theo [kịch bản S-01](../SCENARIO.md), đối chiếu ảnh gốc với [box, mask và visibility](../labels_carla/README.md). Visibility đo phần diện tích đối tượng hiện trong mask. Một đối tượng có thể đạt 100% mà vẫn rất nhỏ hoặc khó thấy do thiếu sáng. Các thông số mưa, mật độ toàn bản đồ, khoảng cách theo mét và cấu hình camera cần nhật ký chạy S-01 để xác nhận.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng** — Trời tối, đèn đường phản nhẹ trên mặt đường. Xe buýt chắn ngang hai làn và người đi bộ ở nửa phải thân xe, gần vạch phân làn. Không thấy vệt mưa rõ.
- **Nhận xét nhãn** — Box người 42×128 px sát đầu và chân, mask tách người khỏi thân xe. Mask xe phủ thân và bánh, visibility 98,6%. Không thấy ô tô nào đủ rõ để bổ sung box.
- **Cần cải thiện kịch bản** — Giữ bố cục làm mẫu đối chứng, tăng mưa từ 42 lên 65 và thử độ đọng nước 60 để vệt mưa và phản xạ dễ phân biệt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng** — Đường hẹp có tường đá bên phải. Tán cây che góc trên trái xe buýt; người đi bộ đã tới gần đầu xe, dưới đèn đường phản sáng trên mặt đường.
- **Nhận xét nhãn** — Mask xe chừa vùng lá che, visibility 93,8%. Box người 48×145 px ôm trọn dáng đi. Ô tô trong metadata có box rỗng và ảnh không cho thấy thân xe đủ rõ để vẽ.
- **Cần cải thiện kịch bản** — Giữ lớp che của tán cây, lấy thêm ba thời điểm người còn khuất, vừa ló khỏi đầu xe và đã băng vào làn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng** — Xe buýt nằm ngang tại đoạn đường rộng có nhiều cột đèn. Người đi bộ đứng trên vùng vạch vàng, nền đường có ánh phản xạ nhẹ và ít xe nhìn thấy.
- **Nhận xét nhãn** — Box người 40×120 px theo dáng hẹp, mask giữ được hình chân. Box và mask xe buýt bám theo biên xe, visibility 98,7%.
- **Cần cải thiện kịch bản** — Bổ sung một xe con chạy ở làn đối diện và lấy cả pha người tiếp cận vạch vàng lẫn pha đã qua vạch.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng** — Thân cây trên vỉa hè trái che một phần đuôi xe buýt. Người ở gần bánh sau và một ô tô đỏ xuất hiện trên đường nhánh bên phải dưới đèn tường.
- **Nhận xét nhãn** — Mask xe buýt chừa phần bị cây che, visibility 92,6%. Box người 44×123 px bao trọn dáng; ô tô bên phải có box 129×39 px và đủ rõ để giữ.
- **Cần cải thiện kịch bản** — Dịch điểm băng qua khoảng 1 m về phía thân cây và lấy thêm frame người còn khuất một phần, giữ ô tô ở đường nhánh để tạo bối cảnh giao thông.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng** — Xe buýt rất lớn, đuôi gần mép trái, đầu hướng về phía vỉa hè có chậu cây. Người đi bộ ở vùng vạch đôi, mặt đường bóng nhẹ nhưng khó thấy mưa đang rơi.
- **Nhận xét nhãn** — Mask người tách khỏi xe. Ô tô ID 4 chỉ còn 55 pixel dưới gầm, box 77×5 px và visibility 1,2%. Giữ nhãn gốc để phân tích che khuất, lọc box này khỏi tập huấn luyện chính.
- **Cần cải thiện kịch bản** — Thử đặt xe buýt ở khoảng 10–12 m và 15 m để có thêm bối cảnh hai bên. Dịch ô tô lệch khoảng 0,8 m để lộ góc thân thay vì chỉ lộ dưới gầm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng** — Xe buýt chắn ngang đoạn cong, cạnh ngôi nhà có mái đỏ. Người đi bộ thấy trọn ở nửa phải thân xe; làn nhìn được khá trống.
- **Nhận xét nhãn** — Box và mask tách rõ người khỏi bánh trước. Người có visibility 100%, phù hợp làm mẫu thấy rõ. Không có box ô tô hiển thị.
- **Cần cải thiện kịch bản** — Thêm nhánh xe buýt dừng chếch 30° tại khúc cua để còn khoảng trống một làn và lấy frame người bắt đầu bước ra.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng** — Ngoài xe buýt và người ở giữa đường, ảnh còn có ô tô sát mép trái và một mảnh xe nhỏ dưới gầm. Có ánh đỏ phản trên mặt đường gần người.
- **Nhận xét nhãn** — Ô tô mép trái bị cắt bởi khung nhưng phần thấy được có box 207×71 px, nên giữ. Ô tô dưới gầm chỉ còn 18,3% visibility và cao 18 px, phù hợp đưa vào nhóm che khuất.
- **Cần cải thiện kịch bản** — Cho ô tô bên trái chạy từ ngoài khung vào hẳn trong khung và lấy thêm frame với mức cắt mép khác nhau.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng** — Xe buýt chắn ngang trong hầm, người ở sát phía cột trái. Đèn trần làm tường phải rất sáng và tạo nhiều mảng phản quang trên đường.
- **Nhận xét nhãn** — Mask người phân biệt được dáng với nền tối, box 49×138 px. Ô tô ID 2 dưới gầm chỉ 38×9 px, visibility 3,1%, nên lọc khỏi tập chính.
- **Cần cải thiện kịch bản** — Lấy một chuỗi từ ngoài trời vào cửa hầm để chuyển dần từ ánh sáng mưa ngoài đường sang tương phản mạnh của đèn hầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng** — Xe buýt nằm chéo nhẹ ở đoạn cong cạnh dãy nhà trắng. Người đi bộ ở sát vạch trắng và gần bánh trước; khoảng đường trống rộng, mưa khó thấy.
- **Nhận xét nhãn** — Box người 43×133 px sát dáng và mask tách khỏi thân xe; mask xe buýt theo đường viền mái. Không có ô tô đủ rõ để tạo box.
- **Cần cải thiện kịch bản** — Dịch điểm băng qua sang làn bên cạnh và thử mưa 60 với độ đọng nước 55 để bề mặt đường có phản xạ rõ hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng** — Đường cong có dải cỏ bên phải, nền cây tối. Người đi bộ đi ngang sát bánh sau và hơi chìm vào vùng tối ở thân xe buýt.
- **Nhận xét nhãn** — Box người 45×129 px có đủ đầu và chân, mask vẫn tách được dáng người ở vùng tương phản thấp. Xe buýt có visibility 98%.
- **Cần cải thiện kịch bản** — Giữ ca tương phản thấp và tạo thêm cặp frame ở góc mặt trời −8° và −12° cùng vị trí để kiểm tra độ khó do ánh sáng.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng** — Xe buýt chắn ngang đoạn sát tường gạch và cột đèn bên phải. Người ở phía trước nửa phải thân xe, ánh đèn tạo mảng sáng trên mặt đường.
- **Nhận xét nhãn** — Người có box 38×115 px và visibility 100%; mask bám chân dù nền có mảng sáng. Dưới gầm không có phần ô tô đủ rõ để thêm box.
- **Cần cải thiện kịch bản** — Cho người thứ hai xuất hiện từ phía tường gạch sau đầu xe, lấy một frame khi mới thấy đầu và vai.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng** — Ở đoạn có dãy nhà nhiều tầng, xe buýt chiếm phần lớn chiều ngang. Người nằm sát bánh sau trong hình, chân ở gần vạch vàng. Đèn đường tạo vài mảng phản xạ.
- **Nhận xét nhãn** — Box người 52×146 px vẫn tách khỏi bánh sau nhờ mask riêng. Xe buýt có mask lớn, visibility 97,8%; không có box ô tô quan sát được.
- **Cần cải thiện kịch bản** — Thử thêm khoảng cách xe buýt 15–18 m để người có kích thước nhỏ hơn và còn thấy nhiều bối cảnh hai làn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng** — Đèn tạo một đốm rất sáng trên tường đá phải. Người đi bộ ở gần giữa đường. Hai ô tô phía trái hoặc dưới gầm xe chỉ lộ từng phần.
- **Nhận xét nhãn** — Ô tô ID 17 có box 23×29 px, visibility 26,5%, nên giữ cho nhóm che khuất. Ô tô ID 2 cao 6 px, visibility 2,8%, nên lọc khỏi tập chính. Box người và mask xe buýt bám theo phần thấy được.
- **Cần cải thiện kịch bản** — Đặt ô tô ID 17 lệch thêm khoảng 1 m về trái và giảm cường độ nguồn sáng rọi tường để có khung thấy rõ đầu xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng** — Người đi bộ ở nửa trái trước xe buýt; ô tô đỏ chạy ngang ở xa bên phải và bị cắt bởi mép khung. Ánh đèn tường làm rõ đường nhánh.
- **Nhận xét nhãn** — Mask ô tô giữ phần hiện trong ảnh, box 181×59 px chạm biên phải, visibility 96,8%. Box người ôm trọn dáng và mask xe buýt tách khỏi ô tô ở xa.
- **Cần cải thiện kịch bản** — Ghi thêm 2–3 frame sớm hơn khi ô tô đỏ còn nằm trọn trong khung để tạo chuỗi cắt mép tự nhiên.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng** — Xe buýt chắn ngang đoạn hẹp có tường đá bên phải. Người đã ở gần bánh trước; mặt đường dưới gầm phản sáng, hai bên ít đối tượng.
- **Nhận xét nhãn** — Box người 38×122 px ôm phần thấy được, visibility 99,9%. Mask xe buýt theo mái và bánh, không có box xe con.
- **Cần cải thiện kịch bản** — Cho một người đi từ phía tường ra trước đầu xe. Ưu tiên lấy frame ở vị trí sát mép xe, trước thời điểm người đã lộ gần như hoàn toàn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng** — Ngoài người băng qua gần đầu xe còn có một người mặc áo xanh trên vỉa hè phải. Vùng vỉa hè sáng hơn vùng phía sau xe buýt.
- **Nhận xét nhãn** — Hai người có mask và box riêng, lần lượt 48×145 và 53×187 px, gần như thấy toàn thân. Đây là ca hai người cùng khung; cả hai box nên giữ.
- **Cần cải thiện kịch bản** — Cho người ở vỉa hè bắt đầu di chuyển từ sau đầu xe buýt, rồi lấy frame khi hai người nhìn chồng lên nhau một phần.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng** — Xe buýt chắn ngang sát tường gạch bên phải, thân xe lớn trong khung. Người nằm trước bánh sau gần vạch đôi; mặt đường phản sáng nhẹ.
- **Nhận xét nhãn** — Box người 53×148 px và mask tách khỏi bánh sau. Xe buýt có visibility 98,4%; không thấy ô tô trong khung.
- **Cần cải thiện kịch bản** — Tạo biến thể xe buýt đỗ sát lề với góc 0–15° so với trục đường. Cho người bước ra từ đuôi xe theo hướng ngược với ảnh hiện tại.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng** — Người đi bộ nằm giữa làn dưới vệt sáng trên đường, phía trước xe buýt chiếm gần hết phần ngang. Bên phải có hàng rào và cây.
- **Nhận xét nhãn** — Person ID 3 có box 52×163 px, một trong các box người lớn nhất lô; mask ôm cả hai chân. Xe buýt có mask rõ và visibility 98,6%.
- **Cần cải thiện kịch bản** — Tăng khoảng cách điểm băng qua từ camera lên 15–18 m để có thêm mẫu người nhỏ, giữ vệt phản sáng làm điều kiện khó.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng** — Ngã tư có đèn tín hiệu đỏ, xe buýt chắn ngang và người nhìn nghiêng ở gần giữa ảnh. Mặt đường có phản xạ nhưng làn giao cắt trống.
- **Nhận xét nhãn** — Box người chỉ rộng 27 px nhưng cao 126 px và visibility 100%. Dáng nhìn nghiêng vẫn rõ, nên giữ box. Không có ô tô quan sát được.
- **Cần cải thiện kịch bản** — Cho xe con dừng đúng vạch và thêm một nhánh người băng qua trên vạch qua đường ở ngã tư.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng** — Dầm cầu cạn ở trên và tường bên phải tạo vùng sáng tối khác nhau. Người đi bộ gần bánh trước; mặt đường dưới cầu có các mảng phản sáng.
- **Nhận xét nhãn** — Box người 41×128 px và mask tách được khỏi phần tối của xe buýt. Xe buýt có visibility 98,6%, không có box ô tô.
- **Cần cải thiện kịch bản** — Giữ nhánh dưới cầu, thêm cặp ảnh ngay ngoài mép cầu với mưa 60 để so sánh cùng vị trí người trong bóng và dưới mưa trực tiếp.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng** — Ở nút giao, đèn pha ô tô bên trái rọi xuống mặt đường, người đi bộ ở gần bánh sau xe buýt. Có tình huống xe con bị thân buýt che.
- **Nhận xét nhãn** — Ô tô ID 4 có box 129×77 px, visibility 58%, nên giữ. Ô tô ID 2 chỉ 6×2 px và 9 pixel mask, nên lọc. Box người 54×154 px vẫn rõ trong vùng phản sáng.
- **Cần cải thiện kịch bản** — Di chuyển ô tô ID 4 từng bước khoảng 0,5 m ra khỏi đuôi xe buýt và lấy frame trước, trong và sau khi vùng đèn pha chiếu lên người.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng** — Cột lớn bên trái hầm che phần đuôi xe buýt. Người đi bộ hiện trọn phía trước nửa phải thân xe, dưới đèn trần.
- **Nhận xét nhãn** — Mask xe buýt dừng ở mép cột, visibility 86,2%. Box người 44×137 px có visibility 100%; độ tối làm bài toán khó dù người không bị che hình học.
- **Cần cải thiện kịch bản** — Dịch điểm băng qua khoảng 1 m về phía cột và ghi thêm pha người mới ló khỏi vùng tối, giữ nguyên đèn hầm để so sánh.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng** — Dưới dầm cầu, xe buýt gần mép vỉa hè phải và người đang đi ngang gần vạch đôi. Đèn dưới cầu chiếu sáng mái xe và mặt đường.
- **Nhận xét nhãn** — Box người 49×153 px và mask ôm cả thân lẫn chân, xe buýt có visibility 98,4%. Các chi tiết qua kính cần xem ảnh phóng to trước khi kết luận có người thiếu nhãn.
- **Cần cải thiện kịch bản** — Thêm một ô tô chạy chậm phía sau xe buýt và đặt thêm vị trí lấy ảnh ở miệng cầu để giảm lặp bố cục.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng** — Cột hầm che một dải lớn giữa xe buýt. Người vẫn có thể nhận ra qua dáng tối ở sát cột, mặt trước và mặt sau xe xuất hiện hai bên cột.
- **Nhận xét nhãn** — Mask xe buýt tách thành hai vùng, box bao cả khe do cột che, phù hợp với một instance có visibility 66%. Người có box 53×150 px, visibility 100% dù tương phản rất thấp.
- **Cần cải thiện kịch bản** — Giữ frame này làm ca khó và dịch đường đi của người ra sau cột theo bước khoảng 0,5 m để bổ sung mức che khuất thật.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng** — Giao lộ tối với vạch qua đường rõ, người ở gần tưởng như hòa vào thân xe buýt. Phía phải còn thấy một phần ô tô sau đầu xe buýt.
- **Nhận xét nhãn** — Ô tô ID 6 có box 57×36 px, visibility 45,7%, nên giữ. Ô tô ID 2 chỉ 3×3 px và 7 pixel mask, nên lọc. Mask người vẫn bám dáng ở nền tối.
- **Cần cải thiện kịch bản** — Cho người băng từ sát mép vạch qua đường và thu hai mức chiếu sáng, với đèn pha bật và tắt, để có mẫu cùng bố cục nhưng khác tương phản.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng** — Bên dưới cầu cạn, đèn vàng và mặt đường bóng khá rõ. Người ở giữa làn, còn ô tô xa bên trái chỉ hiện như một đốm nhỏ.
- **Nhận xét nhãn** — Ô tô ID 4 tuy visibility 100% nhưng chỉ 9×4 px và 27 pixel mask. Lọc khỏi tập chính theo kích thước. Box người 48×146 px và mask xe buýt đủ rõ để giữ.
- **Cần cải thiện kịch bản** — Bổ sung frame khi ô tô xa tiến gần hơn và box đạt ít nhất 20 px mỗi chiều, giữ frame hiện tại cho tập kiểm thử vật rất nhỏ.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng** — Mảng tường tối bên trái che đuôi xe buýt và chiếm một phần lớn ảnh. Người ở sát rìa tường, khó tách khỏi nền bằng mắt thường.
- **Nhận xét nhãn** — Mask xe buýt chừa phần tường, visibility 79,7%. Box người 29×131 px có visibility 100%, nên giữ ca tương phản thấp dù dáng rất tối.
- **Cần cải thiện kịch bản** — Cho người xuất phát sau mép tường và lấy ảnh ở hai mức đèn pha để có cả ca che hình học lẫn ca toàn thân nhưng khó thấy.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng** — Người chính ở gần đầu xe buýt, người thứ hai nhỏ hơn ở vỉa hè phải, phía trước tòa nhà. Mặt đường có phản xạ nhẹ và khá ít xe.
- **Nhận xét nhãn** — Hai người có box 53×152 và 40×92 px; mask tách đúng hai dáng. Cả hai gần như thấy toàn thân và đủ lớn để giữ.
- **Cần cải thiện kịch bản** — Cho người thứ hai đi từ cạnh tòa nhà tới đầu xe buýt, lấy ảnh lúc bước xuống lòng đường và lúc bị thân xe che một phần.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng** — Ở nút giao có đèn đường và cây lớn bên trái, người đi bộ xuất hiện trước vùng bánh sau. Xe buýt rộng, ánh sáng trên mặt đường làm rõ bố cục.
- **Nhận xét nhãn** — Box người 40×131 px ôm dáng, mask tách khỏi bánh sau. Xe buýt có visibility 98,2%; không thấy ô tô đủ rõ để bổ sung.
- **Cần cải thiện kịch bản** — Thu thêm ca có đèn pha từ làn đối diện, thay đổi hướng băng qua và bố trí một xe con dừng tại nút giao.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng** — Xe buýt chắn ngang cạnh tường đá, đốm sáng trên tường rất gắt. Người đứng gần bánh trước, một dải ô tô chỉ lộ dưới đuôi xe.
- **Nhận xét nhãn** — Ô tô ID 2 có box 81×11 px, visibility 9,4%, nên giữ ở tập kiểm thử che khuất. Box người 38×117 px và mask xe buýt rõ.
- **Cần cải thiện kịch bản** — Cho ô tô lệch về trái khoảng 1 m để có chuỗi từ dải dưới gầm đến thấy góc xe. Hạ cường độ đèn rọi tường để giữ chi tiết ở vùng sáng.

## Tổng kết cả lô

- **Ba vấn đề lặp lại nhiều nhất**
  1. Xe buýt chắn ngang và người đi bộ chính xuất hiện trong cả 30/30 ảnh. Visibility của người chính đều từ 99,9% trở lên; chỉ ảnh 16 và 28 có thêm người nhìn thấy, cả hai đều ở vỉa hè và gần như lộ toàn thân. Lô tái hiện rõ bố cục nhưng thiếu pha người vừa ló khỏi xe.
  2. Chỉ 10/30 ảnh có ô tô với box khác rỗng. Trong 14 box ô tô đó, 8 box có ít nhất một cạnh dưới 20 px, nhiều box chỉ là mảnh dưới gầm hoặc vật ở xa. Số xe thấy trong ảnh chỉ phản ánh mật độ trong góc nhìn camera.
  3. Trời tối và mặt đường thường phản sáng, nhưng khó thấy mưa đang rơi. Nhiều ảnh giữ góc nhìn gần ngang thân xe buýt với người ở tiền cảnh, kể cả khi chuyển từ đường mở sang đường hẹp hay hầm.
- **Tình huống còn thiếu** — Người ló một phần từ sau đầu hoặc đuôi xe buýt đang đỗ, trẻ em và người có vóc dáng khác nhau, nhiều người chồng lấn, ô tô cùng làn đủ rõ, và mưa nặng hạt ngoài trời có phản xạ đèn pha. Nên có thêm cảnh không có người để kiểm tra báo động giả.
- **Đề xuất lần chạy sau** — Giữ Town03 và seed 1729 làm lượt đối chứng. Chạy thêm các seed 1730–1732, ba mức mưa 42/65/80 và các góc xe buýt song song lề, chếch 30° và chắn ngang. Lấy frame theo các pha còn khuất, lộ 20–50%, lộ trên 50% và đã băng qua. Bố trí thêm xe con trong góc nhìn, đổi hướng băng qua và ghi cấu hình thực tế cùng số đối tượng nhìn thấy theo frame.
- **Kiểm tra nhãn** — Trong 30 ảnh, box và số pixel trong `objects.json` khớp mask instance, và mọi pixel của mask semantic khớp lớp của instance. Khi tạo tập huấn luyện chính, ưu tiên box đủ lớn và nhận dạng được từ RGB. Giữ các ca cắt biên hoặc che khuất mạnh ở tập kiểm thử, và loại box rỗng khỏi tập box 2D.

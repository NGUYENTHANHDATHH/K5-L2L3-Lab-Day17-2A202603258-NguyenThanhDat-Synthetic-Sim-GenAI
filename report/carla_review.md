# Report review lô ảnh CARLA

Kịch bản đối chiếu: [S-01](../SCENARIO.md) — người băng qua đường trước xe buýt, đêm mưa. Ảnh gốc 960×540; nhận xét nhãn dựa trên overlay trong [labels_carla/](../labels_carla/).

## 01. 0043cbf5.png
![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)
![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)
- Hiện trạng: Bus nằm ngang gần kín hai làn, người đi bộ lộ toàn thân; mặt đường phản sáng nhưng không thấy hạt mưa. Đúng bố cục S-01 nhưng xe con bị che.
- Nhận xét nhãn: Box bus/person ôm sát phần nhìn thấy, person visibility 1.0; car bị che có box null đúng.
- Cần cải thiện kịch bản: Tăng rain lên mức có vệt mưa và thêm frame xe con ló khỏi đầu bus.

## 02. 097fbf54.png
![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)
![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)
- Hiện trạng: Bus áp sát tường đá, người đi bộ ở bên phải; có đèn và phản sáng ướt nhưng không có mưa trực tiếp. Thiếu xe con nhìn thấy.
- Nhận xét nhãn: Box bus/person khớp silhouette; nhiều car/person sau bus visibility 0 được để null.
- Cần cải thiện kịch bản: Giữ ca che khuất nhưng thêm khoảng hở bus–tường để person ló ra theo nhiều mức.

## 03. 1351ff43.png
![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)
![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)
- Hiện trạng: Bus chắn ngang nút giao, người đi bộ phía trước bánh sau; đèn tín hiệu tạo ngữ cảnh. Mặt đường ướt nhẹ, không thấy mưa.
- Nhận xét nhãn: Hai box sát vật và không bị cắt; car bị bus che không có box nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe con tiến đến từ hướng giao cắt và các vị trí person trước/sau đầu bus.

## 04. 1ec8b76a.png
![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)
![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)
- Hiện trạng: Person gần lề trái, bus cắt đường; cây che một phần và xe đỏ ở xa bên phải. Đêm đúng nhưng thời tiết mưa chưa rõ.
- Nhận xét nhãn: Box person/bus sát; car nhỏ bên phải có box riêng, các xe khuất để null.
- Cần cải thiện kịch bản: Cho xe con vào gần vùng xung đột, thêm mưa xiên và tránh cây chạm xuyên thân bus.

## 05. 2b359456.png
![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)
![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)
- Hiện trạng: Bus rất gần camera, person ở giữa làn; một car chỉ còn dải rất mỏng dưới bus. Đây là ca che khuất mạnh.
- Nhận xét nhãn: Box bus/person đầy đủ; car visibility khoảng 0.01 nên nên lọc hoặc giữ riêng làm hard negative.
- Cần cải thiện kịch bản: Tạo frame liền kề với car lộ tối thiểu 20×20 px để học chuyển tiếp che khuất.

## 06. 316d1bd3.png
![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)
![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)
- Hiện trạng: Bus chắn giữa khu dân cư, person sát bánh trước; nền nhà thấp khác các ảnh giao lộ. Phản sáng có nhưng không có mưa rõ.
- Nhận xét nhãn: Box bus/person ôm tốt; đối tượng hậu cảnh bị che hoặc quá nhỏ nên không có box nhìn thấy.
- Cần cải thiện kịch bản: Bổ sung xe con khoảng cách trung bình và person phụ ló ra sau đuôi bus.

## 07. 3c3a5540.png
![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)
![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)
- Hiện trạng: Bus ngang nút giao, person giữa ảnh; xe xanh ở mé trái và xe nhỏ thấp gần bus. Đèn đỏ và đèn xe phù hợp đêm đô thị, nhưng mưa chưa rõ.
- Nhận xét nhãn: Box person/bus đúng; car mé trái rõ, car nhỏ visibility thấp cần kiểm tra khi huấn luyện.
- Cần cải thiện kịch bản: Thêm frame xe đi qua sau person và giảm lặp bus cùng góc ngang.

## 08. 40394169.png
![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)
![nhãn 40394169.png](../labels_carla/overlay/40394169.png)
- Hiện trạng: Cảnh hầm sáng gắt, cột bê tông che mé trái; person lộ cạnh cột và bus chắn làn. Có phản chiếu nước nhưng không phải mưa ngoài trời.
- Nhận xét nhãn: Box person/bus sát; car rất nhỏ ở vùng tối có visibility thấp.
- Cần cải thiện kịch bản: Giảm chênh sáng, thêm mức person bị cột che và frame ra khỏi hầm.

## 09. 4cdef839.png
![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)
![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)
- Hiện trạng: Bus cắt ngang cạnh tòa nhà trắng, person giữa làn, vạch đường rõ. Đêm và nền ướt phù hợp một phần S-01, không thấy mưa.
- Nhận xét nhãn: Box bus/person sát; xe/người nền bị che nên không có box.
- Cần cải thiện kịch bản: Thêm xe chạy tự do hậu cảnh và thay đổi góc camera, không chỉ side-view gần.

## 10. 506e3c94.png
![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)
![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)
- Hiện trạng: Bus ngang đường cong khu dân cư, person bị thân xe che cạnh bánh; không có car thấy rõ. Phản sáng yếu, mưa chưa thể hiện.
- Nhận xét nhãn: Box bus/person đầy đủ; không gán nhãn cho đối tượng khuất là đúng.
- Cần cải thiện kịch bản: Thêm car/person phụ phía đối diện và mưa rõ trên nền tối.

## 11. 5b7d2bfe.png
![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)
![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)
- Hiện trạng: Bus giữa đường có tường gạch và cây; person lộ toàn thân. Ánh sáng đều, mặt đường ướt nhưng thiếu vệt mưa.
- Nhận xét nhãn: Box bus/person khớp; không có car nhìn thấy nên nhãn phù hợp.
- Cần cải thiện kịch bản: Bổ sung car sau bus và đổi vị trí person gần đầu/đuôi bus.

## 12. 6274601d.png
![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)
![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)
- Hiện trạng: Bus rất lớn, person gần bánh sau và nền phố nhà tầng. Đây là ca che khuất tốt nhưng mưa chưa thấy.
- Nhận xét nhãn: Box bus/person bao phần nhìn thấy; không có box giả cho vật sau bus.
- Cần cải thiện kịch bản: Thêm chuỗi person lộ 25%, 50%, 100% để học chuyển tiếp.

## 13. 659549ba.png
![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)
![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)
- Hiện trạng: Bus sát tường đá, đèn chiếu mạnh bên phải và sương nhẹ; person ở giữa. Nền có đèn nhưng không thấy mưa.
- Nhận xét nhãn: Box bus/person sát; vùng sáng gắt có thể làm biên bus loá nhưng hình học đúng.
- Cần cải thiện kịch bản: Thêm exposure thấp và rain nặng, không chỉ đổi vị trí bus.

## 14. 6b3f55f3.png
![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)
![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)
- Hiện trạng: Bus chắn đường, person trước bánh sau; xe đỏ bên phải và đèn phản tường. Có phản sáng ướt nhưng chưa đủ bằng chứng rain=42.
- Nhận xét nhãn: Box person/bus đầy đủ; car đỏ có box rõ, xe nền bị che được bỏ qua.
- Cần cải thiện kịch bản: Cho car đỏ tiến gần person và thêm mưa xiên.

## 15. 72f550e0.png
![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)
![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)
- Hiện trạng: Bus sát tường phải, person gần đầu xe; hành lang hẹp, không có car nhìn thấy và không thấy hạt mưa.
- Nhận xét nhãn: Box bus/person đúng; person không bị che nên giữ làm mẫu visibility cao.
- Cần cải thiện kịch bản: Thêm person bị tường/bus che từng phần và car ngược chiều.

## 16. 8a6f0943.png
![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)
![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)
- Hiện trạng: Bus ngang phố nhà thấp; person cạnh bánh trước và một person phụ trên vỉa hè. Có người phụ phù hợp mục tiêu, nhưng mưa không rõ.
- Nhận xét nhãn: Box bus và person nhìn thấy được; person phụ nên giữ, không gán cây/băng ghế.
- Cần cải thiện kịch bản: Cho person phụ đi từ sau đuôi bus ra thay vì đứng cố định.

## 17. 8ebd5b5d.png
![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)
![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)
- Hiện trạng: Bus chiếm giữa ảnh, person ở mé trái bánh sau; nền tường và hàng cây. Không có car/person phụ rõ, phản sáng nhẹ.
- Nhận xét nhãn: Box bus/person sát và visibility cao; tỷ lệ bus lớn làm nền ít.
- Cần cải thiện kịch bản: Đưa person vào nhiều vị trí ngang đường và thêm car xa.

## 18. 96ed17c4.png
![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)
![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)
- Hiện trạng: Bus tại đoạn đường có vạch chỉ hướng, person băng qua trước thân xe; đèn đường rõ nhưng không có mưa/nước bắn.
- Nhận xét nhãn: Box bus/person ôm sát; vật nền quá nhỏ nên không có box.
- Cần cải thiện kịch bản: Thêm person xa, person bị che nửa thân và rain nhìn thấy.

## 19. 9aa52ae6.png
![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)
![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)
- Hiện trạng: Bus chắn ngang ngã tư nhiều đèn đỏ; person giữa đường. Nền giao lộ tốt nhưng vẫn là side-view sạch, thiếu car thấy rõ.
- Nhận xét nhãn: Box bus/person rõ; không thấy car đủ lớn để gán.
- Cần cải thiện kịch bản: Thêm traffic chéo và góc trước/chéo bus.

## 20. a126bc19.png
![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)
![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)
- Hiện trạng: Bus dưới kết cấu cầu, person bên phải; cột lớn và gầm cầu tạo che khuất. Ánh sáng nhân tạo rõ nhưng không có mưa.
- Nhận xét nhãn: Box bus/person sát; cột/cầu không thuộc taxonomy nên không gán.
- Cần cải thiện kịch bản: Thêm car dưới cầu và biến thiên fog/loá riêng biệt.

## 21. a3cc7d29.png
![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)
![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)
- Hiện trạng: Bus ngang giao lộ, person mé trái; xe xanh phía sau bus bị che một phần. Đèn pha phản chiếu, mưa không thấy.
- Nhận xét nhãn: Box bus/person đúng; car đủ lớn được giữ theo phần nhìn thấy, không kéo box xuyên bus.
- Cần cải thiện kịch bản: Cho car ló ra nhiều mức và thêm person phụ ở đầu bus.

## 22. aa16401a.png
![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)
![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)
- Hiện trạng: Bus trong hầm, cột che gần hết trái; person đi ra vùng sáng. Chênh sáng lớn và phản chiếu mạnh, không phải mưa ngoài trời.
- Nhận xét nhãn: Box bus/person bao phần nhìn thấy; vật ẩn không có box.
- Cần cải thiện kịch bản: Tạo chuỗi tối–sáng và hầm có cửa mở để tách che khuất khỏi nhiễu ánh sáng.

## 23. b5167bd2.png
![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)
![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)
- Hiện trạng: Bus dưới cầu, person giữa làn; vạch vàng và cửa tòa nhà làm mốc. Không có car, nền khá phẳng.
- Nhận xét nhãn: Box bus/person sát và visibility cao; phù hợp kiểm tra detector trong bóng đổ vừa.
- Cần cải thiện kịch bản: Thêm góc bus lệch và car sát mép ảnh.

## 24. ba18d40f.png
![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)
![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)
- Hiện trạng: Cột hầm che phần giữa bus và person gần như chìm trong vùng tối; đây là ca occlusion mạnh, không có car rõ.
- Nhận xét nhãn: Box chỉ bao phần lộ ra, không kéo box xuyên cột; nên giữ visibility thấp.
- Cần cải thiện kịch bản: Sinh mức che 25%, 50%, 75% và frame person hoàn toàn khuất.

## 25. cac46a37.png
![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)
![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)
- Hiện trạng: Bus ngang vạch qua đường, person bên phải; nền tối có sương/đèn xe, car đỏ ở xa chỉ lộ một phần.
- Nhận xét nhãn: Box bus/person sát; car xa đủ thấy nhưng nhỏ, cần cân nhắc ngưỡng diện tích.
- Cần cải thiện kịch bản: Tăng tương phản person và cho car tiến gần vạch qua đường.

## 26. d5f2d73a.png
![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)
![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)
- Hiện trạng: Bus dưới cầu vượt có đèn vàng, person trước bánh sau; phản sáng rõ nhưng không có mưa rơi.
- Nhận xét nhãn: Box bus/person đầy đủ, biên bus hơi loá nhưng hình học đúng; không có car.
- Cần cải thiện kịch bản: Thêm mưa xiên dưới cầu và car ngược chiều.

## 27. dc597ecd.png
![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)
![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)
- Hiện trạng: Bus ở đoạn hẹp cạnh tường, cột tối che trái và person gần cột; toàn cảnh tối hơn nhiều ảnh khác.
- Nhận xét nhãn: Bus visibility khoảng 0.80, person vẫn rõ; phù hợp mẫu occlusion, không nên làm sáng hậu kỳ.
- Cần cải thiện kịch bản: Thêm frame nối tiếp person ló khỏi cột, tách fog khỏi exposure.

## 28. e04b23dc.png
![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)
![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)
- Hiện trạng: Bus chắn ngang phố cao tầng; person chính bên phải và person phụ trên vỉa hè. Đêm đô thị rõ, nền ướt nhưng không thấy mưa.
- Nhận xét nhãn: Box bus và cả hai person nhìn thấy; person phụ nhỏ nhưng đủ pixel nên giữ.
- Cần cải thiện kịch bản: Cho person phụ đi vào vùng bus che rồi xuất hiện lại, thêm car làn đối diện.

## 29. e2d4c819.png
![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)
![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)
- Hiện trạng: Bus chắn giao lộ rộng, person sát bánh sau; nền có cột đèn và tín hiệu nhưng không có car/mưa rõ.
- Nhận xét nhãn: Box bus/person đúng, visibility cao; vật sau bus không lộ pixel nên không gán.
- Cần cải thiện kịch bản: Tăng mật độ car nhìn thấy và thêm person ở khoảng cách xa hơn.

## 30. f49a4e3a.png
![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)
![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)
- Hiện trạng: Bus sát tường đá, person gần bánh trước; cây và tường tạo hành lang. Có đèn/phản sáng nhưng không thấy mưa; car bị che.
- Nhận xét nhãn: Box bus/person sát; car nhỏ visibility dưới 0.1 phù hợp mẫu cực khó hơn mẫu chính.
- Cần cải thiện kịch bản: Bổ sung car đủ lớn, mưa nhìn thấy và tăng khoảng cách camera để giảm lặp bus chiếm toàn ảnh.

## Tổng kết cả lô
- 3 vấn đề lặp lại nhiều nhất: bus luôn nằm ngang và chiếm diện tích lớn; mưa không thể hiện trực tiếp dù mặt đường phản sáng; car/person phụ thường bị che hoặc quá nhỏ nên mật độ nhìn thấy thấp.
- Tình huống còn thiếu: person bước ra từng phần sau bus, car phanh/tránh person, nhiều walker, góc camera trước/chéo, mưa nặng có nước bắn, sương ngoài trời và chuyển tiếp sáng–tối.
- Đề xuất lần chạy sau: Giữ S-01 làm nhóm chuẩn, chạy thêm `bus_distance={6,10,14}m`, `rain={20,42,75}`, `occlusion={25,50,75}%`, 5–10 car và 2–4 walker; lấy frame liên tiếp trước–trong–sau khi person vượt khỏi bus, chia đều góc trước/chéo/ngang.

# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng** — Đèn đường rọi vạch đôi và sườn buýt, người ở giữa lòng đường. Có bố cục S-01 và mặt đường hơi bóng, nhưng vệt mưa khó nhận ra.
- **Nhận xét nhãn** — Mask tách người khỏi sườn buýt; person #3 thấy toàn thân. Car #2 không có pixel nhìn thấy, bỏ khỏi nhãn 2D.
- **Cần cải thiện kịch bản** — Giữ giao lộ, chạy mưa 42 và 65 với cùng camera để so vệt mưa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng** — Cây bên trái che cửa kính; người đã đến gần đầu xe phía tường phải. Đúng cảnh tối, còn giao thông khác gần như khuất hết.
- **Nhận xét nhãn** — Bus #1 còn 93,8%; giữ phần nhìn thấy quanh tán cây. Người #3 đủ thân, các xe bbox null không nên gán.
- **Cần cải thiện kịch bản** — Dời tuyến buýt ra khỏi bồn cây 1 m, đặt thêm ô tô ở làn bên phải để còn thấy thân xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng** — Người ở khoảng giữa thân buýt, phố nhiều cột đèn và nền khá sáng. Xe chắn ngang đúng S-01 nhưng làn ngoài trống.
- **Nhận xét nhãn** — Person #3 có hộp 40×120 px và gần như thấy đủ. Kính xe có nội thất, không xem các hình phía sau kính là người đi bộ ngoài đường.
- **Cần cải thiện kịch bản** — Tạo thêm lượt cùng đường nhưng xe buýt quay ±15° và dự kiến người đi theo chiều ngược lại.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng** — Sát gốc cây trái, người vừa ở mép vỉa; xe đỏ nằm ngoài đầu buýt phía phải. Cảnh tối và có thêm xe thật sự thấy trên ảnh.
- **Nhận xét nhãn** — Giữ car #16 vì box 129×39 px và thấy rõ. Mask buýt bị cây khoét một phần; box vẫn bao hai biên nhìn thấy.
- **Cần cải thiện kịch bản** — Giữ nhánh rẽ này và điều chỉnh vị trí người thêm 1–2 m về lòng đường để có ba thời điểm qua mép vỉa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng** — Buýt rất lớn, gần sát mép trái. Người rõ ở tiền cảnh, chậu cây bên phải. Đúng tình huống chắn ngang nhưng khoảng hở gầm làm xe có vẻ nhấc khỏi nền.
- **Nhận xét nhãn** — Giữ person #3; car #4 chỉ còn dải 77×5 px, visibility 1,2%, lọc khỏi bài toán hộp.
- **Cần cải thiện kịch bản** — Đặt xe theo cao độ mặt đường, tăng khoảng cách hoặc lùi camera để giữ khoảng đệm hai mép.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng** — Góc phố cong với mái nhà đỏ bên phải; người đã sang phía đầu buýt. Đường có vài vùng bóng, còn nước mưa trực tiếp khó thấy.
- **Nhận xét nhãn** — Person #3 44×138 px tách khỏi bánh trước, bus gần đủ mask. Không có car nhìn thấy để bổ sung box.
- **Cần cải thiện kịch bản** — Thêm một lượt camera lệch trái 0,5 m và một xe rẽ ở xa sau đầu buýt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng** — Vỉa chéo đi vào khung, sedan tối cắt mép trái, ánh đỏ hắt dưới thân buýt; người đứng gần tâm.
- **Nhận xét nhãn** — Giữ car #12 cắt biên với cờ truncated; car #7 còn 82×18 px, visibility 18,3%, phù hợp tập ca khó hơn tập chuẩn.
- **Cần cải thiện kịch bản** — Đổi vị trí xe bên trái để có ảnh đủ thân và ảnh cắt biên theo tỷ lệ khác nhau.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng** — Trong hầm, đèn trần và tường trắng nổi hơn nền đường; người sát bánh sau và mặt đường còn bóng. Ngoại cảnh mưa khó xác nhận dưới mái.
- **Nhận xét nhãn** — Car #2 chỉ 38×9 px và 3,1% visibility; lọc khỏi nhóm chuẩn. Tách mask người với bánh bằng phần thân chân thấy rõ.
- **Cần cải thiện kịch bản** — Chia cảnh hầm thành cửa vào, giữa hầm và cửa ra; giảm đèn trần hoặc thêm thích nghi phơi sáng để có tương phản thật hơn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng** — Mặt tiền trắng làm bên phải sáng gắt; người ngay trên vạch trắng trước buýt. Bố cục S-01 rõ nhưng bề mặt khá đồng đều.
- **Nhận xét nhãn** — Box person #3 43×133 px, visibility 100%; tách rõ với bánh trước. Xe còn lại null nên không tìm hộp theo danh sách spawn.
- **Cần cải thiện kịch bản** — Giảm sáng tường/đèn, tạo thêm vùng nước đọng cục bộ gần lề phải thay vì bóng trải đều.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng** — Vạch cong, cỏ phải, người chồng lên vị trí bánh sau trong ảnh. Trời tối đúng S-01, không thấy xe con bên cạnh.
- **Nhận xét nhãn** — Box người vẫn đủ thân; chỉ giữ mask pixel của người, không gộp bánh buýt bên dưới cùng hộp đối tượng.
- **Cần cải thiện kịch bản** — Cho người đi từ mép cỏ, lấy thêm frame trước khi nhập đường và ngay khi vượt qua tâm làn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng** — Đường thẳng, tường gạch và cây vàng bên phải, người cách mép buýt trong hình chiếu rất ít. Vết phản xạ yếu.
- **Nhận xét nhãn** — Person #3 38×115 px, đủ giữ. Bus #1 gần như trọn mask; chỉ có hai đối tượng có pixel.
- **Cần cải thiện kịch bản** — Thêm buýt màu sẫm với người áo tối để giảm lợi thế tương phản của thân buýt trắng.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng** — Buýt chiếm phần lớn chiều ngang, bên phải là tòa nhà bo góc; chân người nằm trên vạch vàng. Ca chắn ngang rõ, đường lại gần như vắng.
- **Nhận xét nhãn** — Person #3 52×146 px vẫn rõ trước bánh, không tạo hộp cho số xe spawn nằm ngoài phần nhìn thấy.
- **Cần cải thiện kịch bản** — Tăng khoảng cách buýt ở một nhánh chạy và đặt xe nền trong vùng camera thực sự nhìn được.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng** — Hai quầng đèn và phản xạ mạnh trên tường phải, buýt nhỏ hơn nhiều ảnh khác, người vẫn thấy đủ.
- **Nhận xét nhãn** — Car #2 còn 80×6 px (2,8%) nên lọc; car #17 còn 23×29 px (26,5%), giữ ở nhóm khó nếu cần ca che khuất.
- **Cần cải thiện kịch bản** — Giữ ca ánh sáng này, ghi thêm ảnh xe #17 lộ dần và hạ độ sáng đốm trên tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng** — Xe thể thao đỏ hiện ở rìa phải cạnh tường, người đứng giữa làn dưới sườn buýt. Cảnh tối có phương tiện thứ hai nhìn được.
- **Nhận xét nhãn** — Car #14 chạm mép phải x=960, giữ box phần thấy, đánh dấu cắt biên. Person #3 đầy đủ, lớp buýt/phương tiện tách đúng.
- **Cần cải thiện kịch bản** — Thêm một lượt camera đổi yaw để xe đỏ vào trọn hình và chạy thêm tốc độ xe con khác nhau.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng** — Buýt chắn sát tường đá, người đã tới gần đầu buýt; vạch và vỉa phản sáng nhưng không có giọt rõ.
- **Nhận xét nhãn** — Person #3 còn 99,9% và bám thân nhìn thấy trước đầu xe, car ở sau xe mất hoàn toàn trong khung.
- **Cần cải thiện kịch bản** — Kéo buýt ra khỏi tường 1 m và thu chuỗi người trước khi ló ra, ló nửa người, rồi hiện đủ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng** — Ngoài người đang băng đường có người áo xanh đứng ở vỉa phải gần ghế. Cảnh này thêm ca gây nhiễu đúng cỡ người.
- **Nhận xét nhãn** — Hai mask person riêng. #7 cao 187 px và visibility 100%, cần giữ cả hai box dù chỉ #3 băng đường.
- **Cần cải thiện kịch bản** — Giữ người chờ làm đối chứng, thêm người cầm ô và hoán đổi ai đi, ai đứng trong các lượt sau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng** — Người ở nửa trái gần bánh sau; tường gạch và mảng cây làm nền tối. Bố cục vẫn gần toàn ngang, nền ít xe.
- **Nhận xét nhãn** — Người #3 53×148 px đầy đủ và mask rõ so với nền; không gán car #2 khi hoàn toàn không thấy.
- **Cần cải thiện kịch bản** — Thử người đi từ phải sang trái ở bối cảnh này và thay dáng đi/chất liệu quần áo.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng** — Buýt lớn, hàng rào trắng bên phải và mũi tên làn dưới người. Phản xạ sáng trước camera rõ hơn giọt mưa.
- **Nhận xét nhãn** — Person #3 cao 163 px, gần như đủ thân; bus #1 có mask gần trọn, giữ box dù hai vùng hộp có chồng lên nhau trong hình.
- **Cần cải thiện kịch bản** — Thêm bản camera cao 1,4 m và 1,8 m, đổi vị trí xe theo làn rẽ đã vẽ sẵn.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng** — Giao lộ rộng, đèn tín hiệu đỏ trong nền, người nhìn gần nghiêng nên thân rất hẹp. Xe vẫn chắn ngang giữa vùng giao cắt.
- **Nhận xét nhãn** — Person #3 rộng 27 px nhưng cao 126 px và visibility 100%, giữ dù box mảnh. Không gán riêng đèn/đồ vật trong kính.
- **Cần cải thiện kịch bản** — Tạo thời điểm người bước theo đường chéo và đổi pha đèn chiếu vào nền ướt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng** — Dưới kết cấu cầu sáng vàng, cột tròn phía phải gần đầu buýt; người nổi trên vạch trắng. Cảnh đêm có mái nên bằng chứng mưa yếu.
- **Nhận xét nhãn** — Box person #3 41×128 px không gộp cột; bus #1 gần đủ và nhận dạng rõ.
- **Cần cải thiện kịch bản** — Chạy chuyển tiếp từ dưới cầu ra trống và đặt người ló ở cạnh cột để tăng ô mẫu che khuất.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng** — Sedan tối lộ từ sau đuôi buýt bên trái, đèn chiếu nền ướt; người ở nửa trái, sát vạch đôi. Đây là ca có xe nền rõ hơn.
- **Nhận xét nhãn** — Giữ car #4 dù chỉ 58% vì box 129×77 px. Lọc car #2 chỉ 6×2 px và visibility 0,1%.
- **Cần cải thiện kịch bản** — Thêm xe đến từ hai hướng và giữ vài mức lộ thân theo khoảng cách camera.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng** — Trụ trái che đuôi buýt trong hầm, đèn trên tường phải chia sáng tối mạnh. Người trước đầu buýt vẫn sáng tương đối.
- **Nhận xét nhãn** — Bus #1 còn 86,2%, giữ box bao các phần lộ. Person #3 đủ thân; không gán car không có pixel.
- **Cần cải thiện kịch bản** — Dời trụ hoặc quỹ đạo để lấy chuỗi che buýt từ 10% đến 40% và thêm xe đi cùng chiều.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng** — Dầm cầu sáng, cửa xanh phải, người gần giữa trên vạch vàng. Xe buýt nằm ngang đúng S-01 nhưng không thấy mưa rơi.
- **Nhận xét nhãn** — Box person #3 49×153 px đầy đủ; mask không bao góc vỉa và chỉ có hai vật thấy được.
- **Cần cải thiện kịch bản** — Bổ sung lượt trời trống trước đoạn cầu và một người mang ô để khác mẫu dáng lặp lại.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng** — Trụ lớn chia buýt thành hai mảng và người nằm trong bóng rất sâu, đường cong qua chuỗi đèn hầm. Vẫn là ca người trước buýt nhưng khó nhìn nhất nhóm hầm.
- **Nhận xét nhãn** — Bus #1 còn 66%, box bao hai phần nên có nền trụ trong hộp, mask loại trụ. Person #3 có visibility 100% hình học dù tương phản rất thấp.
- **Cần cải thiện kịch bản** — Giữ ở tập khó. Chạy thêm hai mức phơi sáng và vị trí người sát cạnh trụ để tách che thật với thiếu sáng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng** — Ảnh tối, mặt đường phản đèn và có vạch qua đường rõ; người gần đầu buýt, xe đỏ lộ bên phải. Dấu hiệu đêm và đường ướt rõ hơn nhiều ảnh.
- **Nhận xét nhãn** — Giữ car #6 còn 45,7%, box 57×36 px và còn nhận dạng. Lọc car #2 chỉ 3×3 px; person #3 đủ thân dù tối.
- **Cần cải thiện kịch bản** — Tạo thêm mưa mạnh có vệt giọt nhìn được và di chuyển xe buýt để người cắt trực tiếp trên vạch.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng** — Dầm thép vàng lặp dài, buýt gần che gần hết nền phía phải, người đi trên phần đường sát tâm. Đèn hắt sáng mặt đường.
- **Nhận xét nhãn** — Car #4 có visibility 100% nhưng chỉ 9×4 px, nên lọc vì kích thước. Person #3 cao 146 px, giữ nguyên.
- **Cần cải thiện kịch bản** — Giữ vật quá nhỏ trong metadata, lấy thêm ảnh xe #4 ở cự ly gần hơn để tăng mẫu xe nền usable.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng** — Tường tối bên trái che đuôi buýt và làm người chìm gần biên sáng. Nền đường đen bóng, có vùng đèn hắt mạnh bên phải.
- **Nhận xét nhãn** — Bus #1 còn 79,7%, mask cắt biên tường; person #3 rộng 29 px nhưng đủ cao 131 px. Visibility cao không bảo đảm dễ nhìn.
- **Cần cải thiện kịch bản** — Tạo chuỗi người sát tường từ tối đến sáng và thêm từng mức độ che 25%, 50%, 75%.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng** — Người chính gần đầu buýt, người thứ hai nhỏ hơn ở vỉa phải dưới tòa nhà bo góc. Cảnh có người ngoài tình huống băng đường.
- **Nhận xét nhãn** — Giữ person phụ #29 40×92 px và 99,9% visibility, tách khỏi person #3. Không được bỏ vì ở rìa khung.
- **Cần cải thiện kịch bản** — Thêm biến thể người phụ vừa bước xuống lề, đổi trang phục và vị trí hai người để tránh lặp.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng** — Đèn phản vào sườn trắng và nhựa đường, người chồng bánh sau trong hình chiếu, có cột tín hiệu phải. Ngoài người chính không thấy người phụ.
- **Nhận xét nhãn** — Person #3 thấy toàn thân 40×131 px; mask người tách phần trước bánh. Car #2 null thì không tạo box.
- **Cần cải thiện kịch bản** — Đổi hướng đèn hoặc đặt xe nền để tạo tương phản ngược, giữ một lượt có người áo mưa sẫm.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng** — Tường đá cạnh đầu xe phản sáng mạnh. Buýt khá xa và người gần bánh trước, mặt đường ẩm nhưng trời không hiện vệt mưa rõ.
- **Nhận xét nhãn** — Car #2 chỉ còn 81×11 px (9,4%) dưới buýt, lọc khỏi tập chuẩn. Person #3 và bus có phần nhìn thấy đủ.
- **Cần cải thiện kịch bản** — Tạo thêm vị trí buýt xoay ±15° để xe con ló đủ, thay đổi vật liệu tường để giảm đốm chói.

## Tổng kết cả lô

**Ba vấn đề lặp lại.** (1) Xe buýt trắng cùng mẫu và người chính cùng kiểu trang phục, thường nằm ngang mặt camera, khiến tổ hợp người–xe quá dễ đoán. Người chính có visibility từ 99,9% trở lên ở cả 30 ảnh. (2) Đêm thể hiện rõ qua bầu trời và đèn đường. Mặt đường nhiều chỗ bóng nhưng ít thấy vệt mưa trực tiếp. Hầm/cầu còn tạo vùng sáng tối rất khác đường ngoài trời. (3) Dù metadata có xe và người nền, chỉ 10/30 ảnh có xe con hiện pixel và 2/30 ảnh có người thứ hai. Nhiều xe rất nhỏ hoặc chỉ lộ một dải dưới buýt.

**Kiểm tra nhãn.** Có 76 hộp có pixel nhìn thấy, gồm 30 bus, 32 person và 14 car. Cả 76 hộp khớp biên của mask instance, số pixel và mã lớp semantic. Trong số 14 car, 8 có ít nhất một cạnh dưới 20 px. Giữ mask gốc để kiểm định nhưng lọc các hộp quá mảnh khỏi tập huấn luyện chuẩn. Trường hợp #24 cho thấy visibility hình học cao không tương đương khả năng nhìn trong bóng tối.

**Tình huống còn thiếu.** Trẻ em ló ra sau đầu buýt, người cầm ô dưới mưa nhìn rõ, người bị che từ 25–75%, xe buýt ở góc chéo, nhiều phương tiện nhìn thấy đồng thời, ngõ chật và cảnh sương hoặc ngược sáng.

**Lần chạy sau.** Giữ một nhóm S-01 đối chứng rồi đổi riêng từng yếu tố. Thử mưa 25/42/65 và độ ướt độc lập, buýt ở 8/12/18 m và yaw lệch khỏi ngang 0/15/30°. Chọn nhiều kiểu người và hướng băng đường. Lấy chuỗi trước khi ló, lộ nửa thân và lộ hoàn toàn. Đặt xe nền vào trường nhìn thực tế và chia theo mức che, thay vì dựa trên số actor spawn.

Nguồn ảnh gốc và nhãn: CARLA Simulator, xem [ATTRIBUTION.csv](../data/class_pack/ATTRIBUTION.csv) và [giấy phép CARLA](../data/class_pack/LICENSES/CARLA.txt).

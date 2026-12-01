# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, mặt đường có phản sáng nhưng khó thấy hạt mưa; xe buýt nằm ngang giữa đường, người mặc đồ nâu đi ngang phía gần camera ở nửa phải ảnh. Đúng bố cục chính của S-01, nhưng người đã lộ toàn thân và bánh xe buýt trông như chưa tiếp xúc chắc với mặt đường; không thấy giao thông nền rõ ràng.
- Nhận xét nhãn: Mask bus bám thân và bánh xe, chừa vùng người đứng phía trước; box person 42×128 px ôm đủ đầu, tay và chân. Visibility của bus là 0,986, person là 1,0: nên giữ cả hai; các đối tượng có bbox=null không được tính thành vật thể nhìn thấy hay kết luận là thiếu box.
- Cần cải thiện kịch bản: Đặt lại cao độ xe buýt theo mặt đường và kiểm tra tiếp xúc bánh; cho người xuất phát ở phía xa xe buýt rồi lấy thêm frame lúc mới ló khỏi đầu xe. Tăng độ rõ của mưa dưới đèn và thêm một xe con nhìn thấy ở làn bên cạnh.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt chắn ngang đường hẹp cạnh tường đá; cây bên trái che một phần cửa kính và phía sau xe, người đi bộ lộ rõ gần đầu xe bên phải. Đường có phản chiếu đèn, phù hợp cảnh tối ẩm ướt, nhưng vị trí xe cắt qua khu vực cây/vỉa hè trông thiếu tự nhiên và mưa chưa nổi bật.
- Nhận xét nhãn: Mask bus chừa vùng thân cây, visibility 0,938; box bao phần xe nhìn thấy kể cả gương nhô bên phải. Person có box 48×145 px, visibility 1,0 và mask tách khỏi bánh xe khá rõ; giữ hai đối tượng này. Cây che xe không đồng nghĩa người bị che.
- Cần cải thiện kịch bản: Dời xe khỏi cây và mép vỉa hè, kiểm tra va chạm với tường; giữ một biến thể cây che xe nhưng đặt hợp lý. Chuyển điểm bắt đầu của người sang sau đầu xe để bổ sung mức che khuất một phần thay vì chỉ người đã ra ngoài hoàn toàn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh giao lộ rộng, nhiều cột đèn; xe buýt gần ngang đường, người đi ở khu vực vạch vàng giữa ảnh. Trời tối và đường hơi bóng đúng một phần S-01, nhưng cảnh rất vắng, người không bị xe che và mưa khó phân biệt; bánh xe có cảm giác nổi trên đường.
- Nhận xét nhãn: Bus có visibility 0,987; person 0,999 với box 40×120 px, đủ lớn để giữ. Mask người đi theo thân và chân, vùng bus bị người che được tách ra; chưa thấy vật thể ngoài xe buýt và người đủ rõ để khẳng định bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Kiểm tra cao độ bánh xe và bóng tiếp xúc; thêm xe con ở nhánh giao lộ để tạo giao thông nền. Lấy các thời điểm người còn ở sau thân xe, vừa lộ đầu và đã bước ra, đồng thời tăng khả năng quan sát mưa trong vùng đèn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây lớn nằm sát bên trái xe buýt, người đi bộ ở gần đuôi xe và mép vỉa hè; có ô tô đỏ trên đường nhánh bên phải. Có ánh đèn và đường ẩm, nhưng người còn sát lề hơn là đang băng giữa lòng đường; xe buýt cắt qua dải vỉa hè nên bố trí chưa tự nhiên.
- Nhận xét nhãn: Bus visibility 0,926 do bị cây và người che; person 1,0 với box 44×123 px, car bên phải 1,0 với box 129×39 px. Mask cây không bị gộp vào bus và ô tô đỏ có nhãn riêng; nên giữ cả ba đối tượng nhìn thấy.
- Cần cải thiện kịch bản: Dịch xe buýt vào lòng đường, tránh cây và kiểm tra bánh xe trên mép lề. Cho người đi từ vùng khuất sang làn xe camera, đồng thời giữ ô tô đỏ ở một vị trí nhìn thấy để duy trì tình huống nhiều lớp.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất lớn, gần mép trái và chiếm phần lớn bề ngang; người đi bộ ở giữa ảnh, phía phải có vỉa hè và chậu cây. Đường có phản sáng nhưng mưa khó thấy; xe chắn cả hai bên đường, bánh xe và thân xe trông lơ lửng, làm giảm độ thật của cảnh S-01.
- Nhận xét nhãn: Bus visibility 0,987 và person 0,999, box người 46×156 px phù hợp để giữ. Car id4 chỉ còn dải 77×5 px dưới xe, visibility 0,012: nhãn phản ánh phần nhìn thấy rất nhỏ nhưng nên lọc khỏi tập box huấn luyện thông thường vì không đủ đặc trưng nhận dạng ô tô.
- Cần cải thiện kịch bản: Giảm mức chiếm khung bằng cách thử khoảng cách camera–bus 12–15 m, chỉnh cao độ xe và tránh vỉa hè. Dời ô tô bị che sang một bên để ít nhất thấy được phần thân rõ ràng; thêm frame người vừa xuất hiện khỏi vùng khuất.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn ngang một đoạn đường cong, phía sau có nhà trắng mái đỏ và lan can; người ở nửa phải ảnh, lộ toàn thân. Trời tối, mặt đường hơi bóng nhưng tín hiệu mưa yếu; xe buýt dường như nổi trên đường và nằm quá sát lan can, còn giao thông nền hầu như không thấy.
- Nhận xét nhãn: Bus visibility 0,985, person 1,0; box người 44×138 px bám phần nhìn thấy, mask người không bị nhập vào thân xe. Hai đối tượng chính đủ rõ để giữ; không nên diễn giải vùng cửa kính tối là một người đi bộ riêng khi chưa có bằng chứng rõ trên RGB.
- Cần cải thiện kịch bản: Đưa xe về mặt đường đúng cao độ, chừa khoảng hở với lan can và thử góc xe buýt 70–90° so với hướng camera. Bổ sung xe con ở đoạn cua và người bị che một phần tại đầu xe để tăng độ khó so với bố cục hiện tại.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngoài xe buýt nằm ngang và người ở gần giữa ảnh, có ô tô xanh đậm ở sát mép trái; một xe khác chỉ ló dưới gầm bus. Đường phản chiếu ánh đèn rõ hơn một số ảnh đầu, nhưng bus vẫn có vẻ cắt qua mép vỉa hè; người chính không bị che, nên mới đạt một phần mục tiêu S-01.
- Nhận xét nhãn: Car id12 có box 207×71 px, visibility 0,935, bị cắt bởi mép trái khung: giữ box phần trong ảnh. Car id7 chỉ còn 82×18 px, visibility 0,183: nên lọc khỏi tập box chính hoặc tách thành ca che khuất nặng. Bus 0,986 và person 1,0 có mask phân biệt rõ, nên giữ.
- Cần cải thiện kịch bản: Dịch camera hoặc ô tô trái để có cả biến thể trọn xe và cắt khung; dịch xe dưới gầm ra đủ thấy thân. Kiểm tra bus với vỉa hè và thêm chuỗi người từ sau xe bước ra, thay vì chỉ tăng số xe bị che hoàn toàn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm có tường gạch trắng, đèn trần sáng và cột lớn bên trái; người đi ở nửa trái phía trước xe buýt. Mặt đường phản sáng mạnh nhưng đây là không gian có mái che, nên không đủ bằng chứng về mưa trực tiếp; xe chắn ngang hầm là bố cục khó hợp lý trong giao thông thông thường.
- Nhận xét nhãn: Bus visibility 0,986, person 1,0; box người 49×138 px và mask tách khỏi xe, nên giữ. Car id2 chỉ có box 38×9 px, visibility 0,031 ở dưới bus: nên lọc vì chỉ là mảnh nhỏ. Phản chiếu trên đường không cần gán thêm box như vật thể thật.
- Cần cải thiện kịch bản: Giữ ảnh như biến thể hầm sáng nhân tạo, nhưng bổ sung cảnh ngoài cửa hầm để thể hiện đêm mưa của S-01. Điều chỉnh vị trí bus cho không va cột/tường và bố trí ô tô lộ rõ hơn ở làn còn lại.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt nằm chéo nhẹ trước dãy nhà trắng, người đi bộ ở nửa phải gần bánh trước; đường có các mảng bóng, trời tối. Đạt thành phần xe buýt và người băng ngang, nhưng thiếu che khuất người, khó thấy mưa; phần bánh xe và bóng tiếp xúc chưa tạo cảm giác xe đặt chắc trên đường.
- Nhận xét nhãn: Bus có visibility 0,988; person 1,0, box 43×133 px đủ lớn và bao trọn hình người. Mask người phủ đúng vị trí tay/chân quan sát được, không kéo sang nền; nên giữ hai nhãn chính, chưa thấy ô tô hay người ngoài đường rõ ràng bị bỏ sót.
- Cần cải thiện kịch bản: Chỉnh tiếp xúc bánh xe và mặt đường; thêm xe con ở xa trước dãy nhà nhưng đủ kích thước để gán nhãn. Thay thời điểm chụp để có người bị đầu xe che một phần, đồng thời tăng tương phản hạt mưa dưới cột đèn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong trong khu nhà thấp và cây xanh, xe buýt chắn ngang lối cong; người đi ở nửa trái gần bánh sau. Ánh sáng nền tối nhưng đường khá sáng, ít dấu hiệu mưa rõ; cảnh vắng và cùng kiểu người/xe với nhiều ảnh khác, trong khi bus có cảm giác nổi trên đường.
- Nhận xét nhãn: Bus visibility 0,98 và person 1,0, box người 45×129 px; mask người tách được với bánh và thân bus. Nên giữ cả hai vì không quá nhỏ hay che nặng, nhưng đây là ca người dễ nhìn chứ không phải người khuất sau xe buýt.
- Cần cải thiện kịch bản: Đặt bus theo độ cong và cao độ mặt đường, thử góc chắn đường ít tuyệt đối hơn để xe vẫn có thể di chuyển hợp lý. Đổi ngoại hình người, thêm người vừa ló khỏi đầu xe và một ô tô ở đoạn cong phía xa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường thẳng cạnh tường gạch và hàng cây, người nằm giữa hai bánh xe buýt trên ảnh, hơi lệch phải. Có các mảng phản sáng trên đường và trời tối, nhưng không thấy mưa rõ hoặc xe nền; bánh trước bus trông cao khỏi mặt đường, khiến tính vật lý chưa thuyết phục.
- Nhận xét nhãn: Bus visibility 0,989; person 1,0 với box 38×115 px, nhỏ hơn một số ảnh cận nhưng vẫn đủ rõ để giữ. Mask người và xe tách nhau tại vùng chồng hình; không có bằng chứng về người bị che một phần trong ảnh này.
- Cần cải thiện kịch bản: Kiểm tra hệ thống treo/cao độ xe tại vị trí spawn; bổ sung cặp ảnh người còn sau xe và đã ra giữa đường. Thay đổi camera–bus trong khoảng 10–15 m, giữ vật thể đủ lớn và thêm xe nền nhìn thấy để tránh lặp cảnh quá đơn giản.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt lớn nằm ngang trước dãy nhà nhiều tầng; người ở nửa trái sát bánh sau và vạch vàng. Đường sáng và hơi bóng dưới trời tối, nhưng mưa yếu về thị giác; người lộ toàn thân, giao thông rất thưa và xe buýt có dấu hiệu nổi ở vùng bánh.
- Nhận xét nhãn: Bus visibility 0,978; person 1,0 với box 52×146 px. Mask đỏ bám đầu, thân và hai chân trước vùng bánh xe, nên giữ; phần xe bị người che không nên tô chồng thành bus. Không thấy thêm xe con đủ rõ trên RGB để kết luận thiếu nhãn.
- Cần cải thiện kịch bản: Đổi vị trí người sang đầu xe phía xa camera rồi lấy frame xuất hiện dần, thay vì chỉ thay vị trí ngang trước thân bus. Chỉnh cao độ bánh, thêm ô tô ở làn bên và tăng hiệu ứng mưa trong vùng đèn chiếu.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt chắn ngang đường cạnh tường đá có vùng đèn chiếu rất sáng; người ở gần giữa, đường ướt phản chiếu đèn. Có xe chỉ ló bên trái và dưới bus, nên mật độ nhìn thấy vẫn thấp; người chính lộ rõ, chưa đáp ứng ca bị xe che của S-01.
- Nhận xét nhãn: Bus 0,989 và person 1,0 (36×113 px) nên giữ. Car id2 chỉ 80×6 px, visibility 0,028: nên lọc; car id17 còn 23×29 px, visibility 0,265: có thể giữ riêng làm ca che nặng vì vượt khoảng 20×20 px, nhưng cần xem RGB cẩn thận vì mảnh xe sát mép bus khó nhận dạng.
- Cần cải thiện kịch bản: Dời car id17 lệch thêm sang trái để thấy được nhiều thân xe, và car id2 ra khỏi vùng gầm bus. Giảm điểm sáng gắt trên tường, tạo hạt mưa dễ thấy hơn và lấy thêm frame người bị xe che một phần.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt gần ngang đường cạnh tường đá, người ở nửa trái và ô tô đỏ ở bên phải, bị cắt một phần bởi mép ảnh. Có đường bóng và trời tối, nhưng không thấy mưa rõ; xe buýt gần như chặn toàn bộ hướng đi, người chính vẫn không bị che.
- Nhận xét nhãn: Bus visibility 0,987, person 1,0 với box 48×140 px; car id14 có box 181×59 px chạm mép phải, visibility 0,968. Giữ cả ba; box car nên bao đúng phần trong ảnh, không mở rộng ra ngoài khung để đoán phần bị cắt.
- Cần cải thiện kịch bản: Dịch ô tô đỏ hoặc camera để có thêm biến thể ô tô nằm trọn khung, giữ ảnh hiện tại làm ca cắt mép. Kiểm tra bus với vỉa hè và điều chỉnh đường đi của người để có giai đoạn bị đầu xe che rồi mới bước ra.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người đứng/đi sát bánh trước và đầu xe bên phải, xe buýt chắn đường cạnh tường đá; phía trái có vỉa hè nhô cao. Đúng cảnh người ở phía gần camera so với bus, nhưng chưa thể hiện rõ người vừa từ sau xe xuất hiện; trời tối, đường phản sáng nhẹ, mưa không nổi bật.
- Nhận xét nhãn: Person visibility 0,999 với box 38×122 px; bus 0,981. Mask người tách khỏi bánh xe dù hai vật chồng hình, box bám phần người nhìn thấy; giữ cả hai. Không nên gọi người bị che chỉ vì nền phía sau là bus, vì visibility gần 1.
- Cần cải thiện kịch bản: Chọn thời điểm sớm hơn lúc người còn sau đầu xe và thêm frame lộ khoảng nửa thân. Dời bus khỏi mép lề, kiểm tra bánh chạm đường và bổ sung xe con có phần thân nhìn rõ ở xa.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ngoài người mặc đồ nâu gần bánh trước bus, còn một người áo xanh đứng trên vỉa hè phải cạnh ghế và thùng rác. Đường có đèn phản chiếu, trời tối; đây là ảnh đa dạng hơn về số người, nhưng cả hai đều lộ rõ, chưa có người phụ khuất sau xe như biến thể S-01 mong muốn.
- Nhận xét nhãn: Có đủ hai nhãn person: id3 box 48×145 px, visibility 0,999; id7 box 53×187 px, visibility 1,0. Bus visibility 0,978; mask hai người tách nhau và không gộp ghế/thùng rác, nên giữ cả ba đối tượng.
- Cần cải thiện kịch bản: Giữ người áo xanh làm bối cảnh vỉa hè, thêm biến thể người này tiến đến mép đường hoặc bị đầu bus che một phần. Thay đổi tốc độ/thời điểm xuất phát của hai người, kiểm tra bus sát lề và tăng dấu hiệu mưa để bám S-01 hơn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt lớn trước tường gạch đỏ và nhà mái ngói; người ở phía trái gần bánh sau, lộ rõ từ đầu đến chân. Trời tối và đường có các mảng phản sáng, nhưng mưa khó nhận ra; giao thông nền vắng và khoảng cách bánh với đường trông chưa tự nhiên.
- Nhận xét nhãn: Bus visibility 0,984; person 1,0 với box 53×148 px. Mask người không nhập vào bánh sau dù sát nhau trên ảnh; nên giữ cả hai, không xem đây là ca person che nặng vì nhãn cho thấy người hoàn toàn nhìn thấy.
- Cần cải thiện kịch bản: Chỉnh tiếp xúc bánh xe, đổi ngoại hình và hướng đi của người thay vì tiếp tục dùng cùng nhân vật đồ nâu. Bổ sung ô tô nền, lấy thời điểm người còn sau bus và giữ một số ảnh đã lộ toàn thân để cân bằng mức che khuất.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt rất lớn nằm ngang đoạn đường hẹp có hàng rào trắng và cây hai bên; người ở nửa phải, phía trước thân xe. Phản chiếu đèn trên đường khá rõ nhưng hạt mưa khó thấy; xe dường như nổi trên đường và chặn gần hết bề ngang, người không bị che.
- Nhận xét nhãn: Bus visibility 0,986; person 1,0 với box 52×163 px, là một người có kích thước lớn trong lô. Mask người bám tay và chân, bus chừa vùng người phía trước; giữ hai đối tượng, nhưng không suy ra có nhiều xe/người chỉ từ mật độ cấu hình mô phỏng.
- Cần cải thiện kịch bản: Giảm kích thước chiếm khung bằng cách thử camera lùi thêm 2–3 m, đồng thời chỉnh cao độ bus. Thêm người nhỏ hơn hoặc bị che một phần ở đầu xe, giữ hàng rào/cây làm nền nhưng tránh để bus va vào hai bên đường.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ có đèn tín hiệu đỏ và nhà gạch; người nhìn gần nghiêng, thân khá hẹp ở trung tâm phía trước bus. Đường tối với phản chiếu nhẹ, không thấy rõ mưa; xe buýt và người đúng bố cục chính S-01, nhưng giao lộ vắng và chưa có che khuất người.
- Nhận xét nhãn: Person có box hẹp 27×126 px, visibility 1,0, phù hợp dáng người nhìn nghiêng và vẫn đủ lớn để giữ. Bus visibility 0,988, mask chừa phần người; chưa thấy đối tượng person/car khác đủ rõ bị bỏ nhãn.
- Cần cải thiện kịch bản: Giữ tư thế nghiêng làm biến thể, thêm hướng nhìn chính diện và người có trang phục khác. Bố trí xe con chờ tại đèn đỏ, lấy frame người từ vùng khuất bước ra và làm rõ mưa dưới hệ thống đèn đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới cầu/công trình trên cao với dầm sáng, cột bê tông và nhà sát đường; người ở nửa phải gần bánh trước bus. Đường phản sáng, nhưng mái che làm tín hiệu mưa trực tiếp yếu; người rõ toàn thân và bus có cảm giác nổi, sát cột phải nên cần kiểm tra va chạm.
- Nhận xét nhãn: Bus visibility 0,986, person 1,0 với box 41×128 px; mask đỏ bám hình người trước bánh xe, box không bao thêm cột bê tông. Nên giữ hai nhãn; phân biệt đường tối dưới cầu với việc người bị che vì ở đây nhãn person vẫn hoàn toàn nhìn thấy.
- Cần cải thiện kịch bản: Dịch bus tránh cột và đặt bánh tiếp xúc mặt đường, giữ ảnh dưới cầu như một biến thể ánh sáng. Bổ sung frame ở vùng ngoài mái che để thể hiện mưa và điều chỉnh người đi từ phía xa đầu xe vào làn camera.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt nằm ngang ở giao lộ dưới công trình trên cao, người ở bên trái phía trước xe; ô tô đen ló ra ở phía trái bus. Mặt đường phản sáng rõ, trời tối nhưng mưa khó thấy; có tương tác nhiều xe hơn các ảnh chỉ bus/người, còn người chính vẫn lộ toàn thân.
- Nhận xét nhãn: Car id4 có box 129×77 px, visibility 0,58, nên giữ như ca ô tô bị che một phần. Car id2 chỉ 6×2 px, visibility 0,001, nên lọc; bus 0,985 và person 1,0 (54×154 px) nên giữ. Không nên mở box id4 xuyên qua bus để bao phần xe không nhìn thấy.
- Cần cải thiện kịch bản: Giữ bố cục ô tô ló bên trái, thay đổi vị trí để có nhiều mức che khuất và tránh va chạm giữa hai xe. Bổ sung người vừa xuất hiện ở đầu bus, kiểm tra cao độ xe và lấy mẫu tại giao lộ với mật độ nhìn thấy đa dạng hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột lớn bên trái che phần sau xe buýt; người đi ở nửa phải trước bánh trước, nhìn rõ nhờ đèn trần. Đường có phản sáng nhưng không cho thấy mưa trực tiếp, bus chắn ngang hầm; đây chủ yếu là ca bus bị cột che, không phải người bị xe buýt che.
- Nhận xét nhãn: Bus visibility 0,862, box 552×249 px bao phần xe còn thấy; mask chừa cột ở bên trái. Person visibility 1,0, box 44×137 px, nên giữ cùng bus. Phần hình chữ nhật box đi qua nền/cột không tự động là lỗi, vì mask mới mô tả chính xác biên đối tượng.
- Cần cải thiện kịch bản: Giữ mức che cột hiện tại để đa dạng bus, nhưng chỉnh đường đi xe tránh giao cắt vật cứng. Thử camera dịch ngang 0,5–1 m và thời điểm người ra khỏi đầu xe để bổ sung che khuất person; thêm cảnh ngoài hầm cho yêu cầu mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt rất lớn dưới dầm cầu cạnh tòa nhà gạch đỏ; người ở giữa, hơi lệch phải, toàn thân nổi rõ trước mảng trắng của xe. Có ánh đèn vàng và đường bóng nhưng không thấy mưa trực tiếp; bus chắn cả đường, bánh xe trông nổi và cảnh thiếu phương tiện khác.
- Nhận xét nhãn: Bus visibility 0,984; person 1,0 với box 49×153 px. Mask người tách tay và chân khỏi bus, còn ghế trong cửa kính thuộc hình ảnh xe chứ không phải người đi bộ cần tự thêm nhãn. Giữ hai đối tượng rõ ràng này.
- Cần cải thiện kịch bản: Chỉnh cao độ xe và khoảng cách camera để bus không luôn chiếm phần lớn khung. Tạo biến thể người bị che một phần, thêm xe con nhìn thấy ở làn bên và chuyển một số frame ra khỏi mái cầu để quan sát mưa tốt hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột hầm lớn giữa ảnh che một phần đáng kể xe buýt; người mặc đồ tối nằm trước vùng cột nên rất khó nhìn trên RGB. Đường có phản sáng và đèn hầm, nhưng không có bằng chứng mưa trực tiếp; đây là ca thiếu sáng và bus bị cột che, người không thực sự bị cột che theo nhãn.
- Nhận xét nhãn: Bus visibility 0,66; mask tách thành các vùng hai bên cột, box bao chung các phần còn thấy là hợp lý. Person visibility 1,0, box 53×150 px bám người dù tương phản rất thấp: giữ làm ca khó vì thiếu sáng, không gắn lý do che khuất chỉ dựa vào RGB tối.
- Cần cải thiện kịch bản: Giữ một số ảnh tối như hiện tại, đồng thời thêm đèn hắt hoặc điều chỉnh phơi sáng để có mức sáng trung gian. Dịch camera/cột tương đối để tạo nhiều mức bus bị che; muốn có person che khuất thật cần đổi vị trí người sang sau cột hoặc sau đầu xe.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch sang đường rõ, người đứng/đi trên vạch ở nửa phải trước bus; ô tô đỏ chỉ ló gần đầu xe bên phải. Cảnh tối hơn nhiều ảnh ngoài trời khác, mặt đường có phản chiếu nhưng mưa chưa rõ; bố cục sang đường hợp lý hơn, song người vẫn hoàn toàn lộ ra và bánh bus trông nổi.
- Nhận xét nhãn: Bus visibility 0,987, person 1,0 (33×117 px), nên giữ. Car id6 còn 57×36 px, visibility 0,457: giữ như ô tô che một phần; car id2 chỉ 3×3 px, visibility 0,002: nên lọc. Mask car id6 chỉ nên bao phần ló ra bên phải bus.
- Cần cải thiện kịch bản: Giữ vị trí vạch sang đường, cho người đi từ phía xa bus qua mép đầu xe rồi vào vạch. Chỉnh tiếp xúc bánh, thay đổi khoảng hở giữa ô tô đỏ và bus, thêm biến thể đèn pha/mưa để tăng độ khó có kiểm soát.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới dầm cầu có ánh sáng vàng, bus nằm ngang và người lộ rõ gần giữa ảnh; đường phía trái kéo dài, có một xe rất nhỏ ở xa. Mặt đường phản sáng nhưng hạt mưa khó thấy, xe buýt vẫn có vẻ nổi; cảnh thiên về hai vật thể lớn hơn là mật độ giao thông cao.
- Nhận xét nhãn: Bus visibility 0,987 và person 1,0 (48×146 px) nên giữ. Car id4 có visibility 1,0 nhưng box chỉ 9×4 px: nên lọc do kích thước quá nhỏ, cho thấy nhìn thấy hoàn toàn không có nghĩa đủ thông tin để nhận dạng. Mask hai vật thể chính bám biên quan sát được.
- Cần cải thiện kịch bản: Đưa ô tô ở xa lại gần hoặc thêm ô tô khác có kích thước ít nhất khoảng 20×20 px trong ảnh. Chỉnh cao độ bus, thay đổi điểm xuất hiện của người và bổ sung cảnh ngoài mái cầu để làm rõ mưa thay vì chỉ dựa vào đường bóng.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh rất tối tại đoạn đường cạnh mảng tường/công trình lớn bên trái; vật cản này che phần sau bus, người ở sát ranh giới tối phía trái xe. Có phản chiếu đèn trên đường nhưng mưa không rõ; người khó phát hiện vì tương phản thấp, còn xe buýt chắn ngang lối đi.
- Nhận xét nhãn: Bus visibility 0,797, box bắt đầu ở x=342 do phần trái bị vật cản che; mask không tô lên vật cản. Person visibility 1,0, box hẹp 29×131 px: nên giữ như ca tối/nhìn nghiêng, không coi là người bị che nặng. Có thể rà trực tiếp RGB ở độ phóng lớn vì overlay làm người nổi bật hơn thực tế.
- Cần cải thiện kịch bản: Thêm nguồn sáng nhẹ hoặc thay phơi sáng theo nhiều mức, giữ một phần ảnh tối để đánh giá độ khó. Dịch camera ngang 0,5–1 m và điều chỉnh người đi sau vật cản để tạo che khuất thật; kiểm tra bus không va vào tường và vỉa hè.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt nằm ngang trước dãy nhà nhiều tầng; người chính ở gần đầu xe bên phải, có người áo kẻ đứng xa hơn trên vỉa hè phải. Trời tối, đường phản sáng nhẹ nhưng mưa yếu; có hai người nên đa dạng hơn phần lớn lô, song cả hai đều gần như nhìn thấy toàn thân.
- Nhận xét nhãn: Bus visibility 0,98; person id3 có box 53×152 px, visibility 1,0; person id29 có box 40×92 px, visibility 0,999. Cả hai người đều đủ lớn để giữ, người sát mép phải đã có nhãn nên không bị bỏ sót. Mask tách hai người khỏi bus và nền nhà.
- Cần cải thiện kịch bản: Giữ người phụ trên vỉa hè và thêm biến thể bị đầu xe che một phần, không luôn đặt người phụ ở vùng trống. Đổi trang phục/người chính, lấy frame trước và sau lúc bước ra khỏi đầu bus, đồng thời tăng khả năng quan sát mưa trên nền tối.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn ngang giao lộ có đèn tín hiệu, người ở nửa trái trước bánh sau; ảnh có cảm giác hơi nhòe ở người và một số biên xe. Mặt đường phản sáng, trời tối nhưng mưa khó phân biệt; người lộ toàn thân, xe con không thấy rõ và bus vẫn thiếu cảm giác tiếp xúc chắc với mặt đường.
- Nhận xét nhãn: Bus visibility 0,982, person 1,0 với box 40×131 px. Mask và box bao hình người chính, nhưng biên RGB mềm hơn biên nhãn mô phỏng nên cần lưu ý khi dùng làm dữ liệu huấn luyện; giữ ảnh như ca biên hơi nhòe, không kết luận lệch nhãn chỉ từ vùng mờ quanh người.
- Cần cải thiện kịch bản: Kiểm tra thiết lập motion blur/thời gian phơi sáng và lưu thêm ảnh nét cùng bố cục để so sánh. Chỉnh tiếp xúc bánh xe, thêm người mới ló ra từ vùng khuất và một ô tô nhìn thấy tại giao lộ; làm rõ mưa mà không làm toàn cảnh nhòe quá mức.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt ngang đường cạnh tường đá có điểm sáng đèn pha gắt; người ở bên phải trước bánh trước, ô tô chỉ ló thành dải dưới phía trái bus. Đường phản sáng nhưng mưa chưa rõ; bối cảnh tường đá lặp lại nhiều lần trong lô, người không bị che nên chưa bổ sung tình huống hiếm mới.
- Nhận xét nhãn: Bus visibility 0,985, person 1,0 với box 38×117 px, nên giữ. Car id2 có box 81×11 px, visibility 0,094: nên lọc khỏi tập box chính vì quá mỏng, khó nhận dạng ô tô; không mở box để bao phần xe bị che hoàn toàn phía sau bus.
- Cần cải thiện kịch bản: Dời ô tô khỏi vùng gầm để thấy được phần thân rõ, thử camera lệch ngang và góc bus khác để giảm lặp bố cục. Giảm điểm sáng gắt trên tường, thêm frame người mới ló khỏi đầu xe và đổi vị trí đường/phông nền cho lần chạy sau.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:**
  1. **Thiếu che khuất người và thiếu đa dạng nhân vật:** cả 30 ảnh đều có người chính id3 gần như lộ hoàn toàn (visibility 0,999–1,0); chỉ ảnh 16 và 28 có thêm một người ngoài đường, cũng gần như không bị che. Nhân vật chính mặc đồ nâu và xe buýt trắng–xanh lặp lại, nên lô nghiêng về nhận diện người trước thân xe hơn là người bất ngờ xuất hiện từ sau xe.
  2. **Bố trí xe và tiếp xúc mặt đường chưa tự nhiên:** nhiều ảnh cho cảm giác bánh xe buýt nổi trên đường; một số cảnh xe chắn toàn bề ngang, cắt qua vỉa hè hoặc nằm rất sát cây, tường, cột. Cần kiểm tra trong mô phỏng để xác định lỗi cao độ/va chạm, không chỉ sửa nhãn. Bối cảnh có thay đổi giữa giao lộ, khu nhà, hầm và dưới cầu, nhưng nhóm tường đá và kiểu bố cục bus ngang đường xuất hiện nhiều.
  3. **Điều kiện đêm mưa và giao thông nhìn thấy chưa đủ rõ:** trời tối và mặt đường bóng xuất hiện thường xuyên, nhưng khó quan sát mưa trực tiếp; các cảnh hầm/dưới mái che càng ít thể hiện được mưa. Trong 30 ảnh có 32 person, 30 bus và 14 car có bbox khác null, nhưng 8/14 box car có chiều rộng hoặc cao dưới 20 px; chỉ 6 box car đạt ít nhất 20×20 px. Vì vậy số đối tượng spawn tối đa 40 xe/20 người không đại diện cho mật độ nhìn thấy trong camera; chưa thể kết luận sai cấu hình chỉ từ ảnh.
- **Tình huống còn thiếu:** người chỉ ló đầu hoặc nửa thân khỏi đầu xe, nhiều người bị che ở các mức khác nhau, trẻ em/người cao tuổi và trang phục đa dạng; ô tô nhìn thấy rõ thay vì chỉ dải dưới gầm bus; nhiều mức mưa, sương mù, ngược sáng và chói đèn pha; đường phố Việt Nam với ngõ hẹp, xe hai bánh, giờ tan tầm. Cần thêm cả ảnh không có người băng qua để cân bằng và tránh mô hình mặc định mọi xe buýt đều đi cùng người.
- **Đề xuất kịch bản cho lần chạy sau:**
  - Kiểm tra bounding box 3D/va chạm của xe buýt, căn cao độ bánh theo mặt đường và chạy mô phỏng ổn định trước khi chụp. Giữ khoảng cách 10–12 m của S-01 làm cấu hình gốc, bổ sung 12–15 m; thử góc bus 60°, 75°, 90° và camera lệch ngang ±0,5–1 m. Các góc khác 90° là biến thể bổ sung, cần ghi riêng với cấu hình gốc.
  - Cho người xuất phát ở phía xa xe buýt, đi qua mép đầu xe; lấy chuỗi frame với visibility mục tiêu khoảng 0,1–0,3, 0,3–0,7 và trên 0,7, cùng trạng thái đã lộ toàn thân. Thay người, trang phục, chiều đi, tốc độ và thêm người phụ; kiểm tra tỷ lệ che thực tế từ nhãn sau khi sinh.
  - Giữ bộ thời tiết gốc (mặt trời −8°, mưa 42, mây 66, sương 12) để đối chiếu, thêm các lần chạy mưa 65/85 và mặt trời −15°; điều chỉnh đèn/phơi sáng, độ ướt và vũng nước để mưa có dấu hiệu quan sát được. Tách nhóm hầm khỏi cảnh ngoài trời, không dùng đường bóng trong hầm làm bằng chứng duy nhất cho mưa.
  - Bố trí một số ô tô ở làn bên hoặc sau đầu xe có phần thân đủ lớn trong ảnh, thay vì chỉ tăng tổng số xe trên bản đồ. Lọc box quá nhỏ hoặc gần như bị che hoàn toàn khi xuất tập huấn luyện; giữ riêng các ca che nặng đủ nhận dạng. Đối tượng bbox=null vẫn có thể giữ trong metadata mô phỏng nhưng không tạo box 2D giả.
  - Chọn mẫu đa dạng theo địa điểm, góc nhìn, mức sáng và mức che; giảm frame gần trùng. Dùng ảnh AI bổ sung 5 nhóm của đề: trẻ em sau xe buýt, đêm mưa, ngõ hẹp, sương mù/ngược sáng và giờ tan tầm ở Việt Nam; vẫn rà biến dạng và gán box thủ công.

**Cách đọc kết quả:** nhận xét trên dựa vào RGB, overlay và `labels_carla/objects.json`; các số visibility là từ metadata, không suy ra chỉ từ độ sáng ảnh. Chưa thể xác minh chính xác seed, thời tiết số, khoảng cách 10–12 m, thông số camera hoặc tổng số actor chỉ bằng ảnh. Mask/box nhìn chung khớp các vật thể chính ở mức quan sát; các mảnh car quá nhỏ là vấn đề chọn dữ liệu cho nhận diện, không tự động là lỗi nhãn mô phỏng.

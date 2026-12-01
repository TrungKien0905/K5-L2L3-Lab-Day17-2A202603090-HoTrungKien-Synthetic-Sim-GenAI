# Report review lô ảnh CARLA

Đánh giá 30 ảnh theo [kịch bản S-01](../SCENARIO.md). Trong mỗi cặp, ảnh trên là ảnh gốc, ảnh dưới là ảnh vẽ khung bao (box) và vùng đối tượng (mask). Tỉ lệ nhìn thấy (visibility) và kích thước box lấy từ [nhãn mô phỏng](../labels_carla/objects.json). Các đề xuất lọc bên dưới áp dụng cho từng box khi tạo tập huấn luyện hoặc đánh giá.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Người áo nâu đã ra giữa đường, ngay trước sườn xe buýt. Hai vạch vàng và vệt sáng trên mặt đường giúp nhận ra vị trí người dưới trời tối, nhưng khó thấy hạt mưa.
- Nhận xét nhãn: Mask đỏ tách được chân người khỏi vạch trắng. Box xe buýt rộng hơn phần thân do bao cả gương bên phải. Cả hai nhãn đều nên giữ.
- Cần cải thiện kịch bản: Cho người xuất phát ở phía khuất sau đầu xe và lấy thêm khung hình ngay lúc vừa ló ra.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đầu xe buýt gần tường đá bên phải, đuôi vắt qua bó vỉa bên trái. Đèn đường phản xuống nền ướt. Người đã hiện trọn trước bánh trước.
- Nhận xét nhãn: Tán cây che một phần nóc và cửa kính bên trái. Mask xe chừa đúng khoảng lá, với visibility 93,8%. Mask người tách khỏi bánh dù quần áo và lốp cùng tối màu.
- Cần cải thiện kịch bản: Dịch điểm đặt xe ra giữa phần đường và xoay đầu xe chếch khỏi tường. Giữ cây ở tiền cảnh để còn trường hợp che một phần nóc.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Người đang bước trên vạch vàng trước thân xe. Giao lộ có đèn tín hiệu và đèn đường, nền khá sáng so với bầu trời. Bố cục đúng S-01 ở lúc người đã băng ra.
- Nhận xét nhãn: Box người 40 × 120 px vừa từ đầu đến chân. Mask vẫn phân biệt hai chân với vạch đường dù màu giày gần màu nền.
- Cần cải thiện kịch bản: Giữ giao lộ này, cho một xe con đi vào nhánh bên phải sau khi người bắt đầu băng để có thêm phương tiện nhìn thấy được.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Gốc cây bên trái che đuôi xe buýt. Người còn ở trên phần hè sát bánh sau, trong khi một ô tô đỏ hiện rõ ở đường nhánh bên phải. Đây là thời điểm trước khi người bước xuống làn xe.
- Nhận xét nhãn: Mask xe buýt dừng ở thân cây. Ô tô đỏ có box riêng 129 × 39 px và mask theo thân xe. Nên giữ cả ba lớp trong ảnh này.
- Cần cải thiện kịch bản: Kéo dài quỹ đạo người từ hè qua bó vỉa và ghi thêm ảnh lúc chân đầu tiên chạm lòng đường.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chiếm gần hết chiều ngang khung, bánh trước áp vào bó vỉa cạnh các chậu hoa. Người hiện trọn giữa đường. Mặt đường sáng loang nhưng mưa khó nhận ra.
- Nhận xét nhãn: Box và mask người khớp với dáng bước. Dưới gầm, box car #4 rộng 77 px nhưng chỉ cao 5 px, thực tế có 55 pixel xe. Nên lọc mẫu xe này khi huấn luyện phát hiện.
- Cần cải thiện kịch bản: Dịch xe con sang bên để phần đầu xe lộ khỏi sườn buýt. Giữ một ảnh ở vị trí hiện tại để đối chiếu mức che khuất.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Người ở nửa phải thân xe, phía sau là hàng rào và nhà mái đỏ. Đường cong sang trái còn trống. Người nổi rõ trên nền thân xe trắng trong cảnh chập tối.
- Nhận xét nhãn: Box đỏ ôm cả cánh tay và hai bàn chân. Mask vàng dừng ở đường viền người dù hai box chồng nhau. Hai đối tượng đều đủ rõ để giữ.
- Cần cải thiện kịch bản: Đảo chiều băng từ phía nhà mái đỏ và lùi thời điểm bắt đầu chụp về lúc người còn sát đầu xe buýt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Trước dãy nhà đỏ, một xe con lọt vào từ mép trái, một xe khác chỉ ló dưới gầm buýt. Người đã đi tới giữa sườn xe. Ánh đỏ hắt xuống nền đường ướt.
- Nhận xét nhãn: Giữ car #12 ở mép trái vì còn thấy gần cả thân. Car #7 chỉ lộ một dải 82 × 18 px dưới gầm, visibility 18,3%. Tách nhãn này vào nhóm che nặng khi đánh giá.
- Cần cải thiện kịch bản: Thay đổi thời điểm xe phía sau đi qua để có thêm ảnh thấy được cả đèn và một phần thân xe ngoài mép buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe chắn ngang một đoạn hầm sáng đèn, người ở sát bánh sau bên trái. Nền bóng và tường gạch phản sáng mạnh. Trong hầm khó xác nhận điều kiện mưa ngoài trời của S-01.
- Nhận xét nhãn: Mask người rõ cả hai chân trên nền ướt. Sát đuôi buýt có box car #2 chỉ 38 × 9 px, visibility 3,1%. Nên giữ người và buýt, lọc box xe con khỏi tập phát hiện thông thường.
- Cần cải thiện kịch bản: Dời vị trí gặp nhau tới cửa hầm để cùng thấy vùng có mái che và phần mặt đường ngoài mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Người đi qua vạch trắng ở phía bánh trước, sau xe là dãy nhà trắng có nhiều cửa sổ. Đường vắng, thấy phản sáng nhẹ ở bên trái. Tình huống đã qua giai đoạn người bị khuất.
- Nhận xét nhãn: Mask người theo được cả bàn chân trên vạch trắng. Box buýt bao cả gương nổi trên nền tường nhà, và không lấn gương sang lớp người.
- Cần cải thiện kịch bản: Bổ sung ảnh sớm hơn khi người mới đi qua mép đầu xe, giữ dãy nhà sáng để so sánh độ tương phản ở hai vị trí.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt nằm ngang khúc đường cong, bánh trước trông như chạm dải cỏ bên phải. Người đi ngay trước bánh sau. Bóng cây và mặt đường ít phản quang làm dấu hiệu mưa khá yếu.
- Nhận xét nhãn: Quần tối chồng lên lốp tối nhưng mask người vẫn tách được hai đối tượng. Box người cao 129 px, đủ lớn để giữ cho ca tương phản thấp.
- Cần cải thiện kịch bản: Xoay buýt theo tiếp tuyến của khúc cua và dịch bánh trước vào lòng đường, rồi cho người băng từ phía dải cỏ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Trên đoạn đường thẳng có tường gạch và cột đèn bên phải, người ở giữa hai bánh buýt. Mặt đường có các mảng sáng cạnh thẳng khá đều, khiến vệt ướt trông nhân tạo.
- Nhận xét nhãn: Box người 38 × 115 px bao vừa dáng bước. Mask xe giữ được gương nhỏ phía phải trên nền cây, còn mask người dừng ở đế giày.
- Cần cải thiện kịch bản: Thử hai mức đọng nước tại cùng vị trí và đối chiếu hình dạng vệt phản sáng dưới đèn đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt ở gần camera, người bước ngang ngay trước bánh sau trên nền vạch vàng. Dãy nhà có cửa cuốn bên phải còn rõ, nhưng ngoài hai đối tượng chính thì đường khá vắng.
- Nhận xét nhãn: Giày và ống quần sẫm màu trùng nền lốp. Mask đỏ tách được người khỏi bánh, box 52 × 146 px đủ rõ để giữ.
- Cần cải thiện kịch bản: Cho một xe con xuất hiện từ làn bên phải, lệch khỏi thân buýt để có cả người trước bánh và xe ở hậu cảnh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt chắn đường giữa vỉa hè trái và tường đá phải. Một mảng đèn sáng rọi lên tường, người đứng nổi trên vạch làn. Hai ô tô phía sau chỉ lộ từng phần.
- Nhận xét nhãn: Car #17 ló cạnh đuôi buýt, box 23 × 29 px, visibility 26,5%. Car #2 dưới gầm chỉ cao 6 px. Giữ #17 cho nhóm che khuất và lọc #2 khi đánh giá khả năng nhận ra xe.
- Cần cải thiện kịch bản: Đổi vị trí ngang của hai xe phía sau để thu thêm một ảnh còn thấy ít nhất nửa thân xe cạnh đuôi buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đèn chiếu sáng tường đá phía sau. Người đang băng qua nửa trái của thân buýt và một ô tô đỏ xuất hiện ở mép phải. Cả ba lớp của S-01 cùng nhìn thấy được.
- Nhận xét nhãn: Box ô tô đỏ kết thúc đúng biên phải ảnh, mask xanh bám theo thân và bánh. Người có mask riêng dù phần đầu chồng lên dải sơn trên buýt.
- Cần cải thiện kịch bản: Lấy thêm khung sớm hơn trong lượt chạy của ô tô đỏ để có cặp ảnh xe vừa chạm biên và xe nằm trọn trong khung.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người sát bánh trước cạnh tường đá phải, đuôi buýt vắt qua phần hè bên trái. Trên nền tối có vệt phản sáng dưới đèn. Bố cục cho thấy người đã ở phía camera.
- Nhận xét nhãn: Mask tách người khỏi bánh và cản xe. Dù hai vật chồng hình trong ảnh, visibility của người là 99,9%. Giữ làm ví dụ người gần như hiện trọn.
- Cần cải thiện kịch bản: Dịch điểm xuất phát của người sang phía bên kia đầu buýt và chụp dày hơn khi người đi qua mép cản trước.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người ở gần đầu buýt. Một người bước ở mép lòng đường, người áo xanh đứng trên hè cạnh ghế. Đèn hắt xuống mặt đường làm vị trí hai người khá dễ phân biệt.
- Nhận xét nhãn: Hai người có box và mask riêng. Người trên hè gần camera hơn, box cao 187 px, người cạnh bánh cao 145 px. Cả hai đều hiện trọn và nên giữ.
- Cần cải thiện kịch bản: Giữ một người đợi trên hè, cho người kia đi từ phía khuất của buýt ra lòng đường để có hai hành vi trong cùng khung.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người bước sang trái qua vạch vàng kép, ngay phía trái bánh sau. Xe buýt chắn nhiều làn trước dãy tường gạch. Mặt đường loang sáng trong khi bầu trời còn tối.
- Nhận xét nhãn: Box người 53 × 148 px bao đủ bước chân đang tách ra. Mask đỏ bám theo dáng nghiêng sát lốp mà vẫn chừa khoảng nền giữa hai chân.
- Cần cải thiện kịch bản: Cho người băng theo chiều ngược lại ở cùng vị trí xe, lấy ảnh theo từng bước qua vạch vàng để đa dạng dáng đi.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Sườn buýt chiếm phần lớn khung, người đi giữa hai bánh cạnh mũi tên rẽ phải trên mặt đường. Hai bên có hè và hàng rào trắng. Người ở gần nên dễ thấy dù trời tối.
- Nhận xét nhãn: Người có box 52 × 163 px và mask rõ tới hai bàn chân. Mũi tên sơn sáng cạnh người vẫn thuộc nền. Giữ ảnh làm trường hợp người ở gần camera.
- Cần cải thiện kịch bản: Lùi xe gắn camera thêm khoảng 3 m và giữ nguyên quỹ đạo băng để có cùng tình huống với người nhỏ hơn trong ảnh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt chắn ngang giao lộ có đèn đỏ. Người nhìn nghiêng ngay giữa khung, hai chân gần thẳng hàng. Trời tối và nền có phản sáng, nhưng giao lộ vắng xe khác.
- Nhận xét nhãn: Box người chỉ rộng 27 px nhưng cao 126 px, phù hợp dáng nghiêng. Mask theo thân và chân, nên giữ dù box hẹp.
- Cần cải thiện kịch bản: Dịch thời điểm lấy ảnh nửa bước chân và bổ sung một xe dừng chờ đèn ở nhánh đối diện.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới dầm cầu, người đi trước bánh trước và cột bê tông đứng ngay sau đầu buýt. Bề mặt đường sáng dưới dầm, khó phân biệt phản sáng do đèn với dấu hiệu mưa.
- Nhận xét nhãn: Box xe bao cả gương cạnh cột. Mask tách thân xe khỏi cột và tách người khỏi bánh. Cả người lẫn xe đều có đường bao đủ rõ.
- Cần cải thiện kịch bản: Dịch điểm dừng buýt ra khỏi cột khoảng một chiều rộng làn, rồi lấy thêm góc nhìn có cả phần đường ngoài gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đầu một ô tô có đèn sáng ló ra từ bên trái đuôi buýt. Người đi phía trước bánh sau và không bị xe che. Đây là cảnh có giao thông phía sau đúng với S-01.
- Nhận xét nhãn: Giữ car #4 vì thấy được đầu xe và 58% diện tích chiếu của nó. Car #2 chỉ có 9 pixel trong box 6 × 2 px dưới gầm, nên lọc riêng nhãn này.
- Cần cải thiện kịch bản: Thay đổi khoảng cách dọc giữa hai ô tô để xe thứ hai cũng ló khỏi mép buýt trong một số khung.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trụ hầm lớn bên trái che phần đuôi buýt. Người đi trước bánh phải, trong vùng sáng hơn trụ. Bối cảnh phù hợp để xem che khuất do hạ tầng, khó đánh giá mưa từ trong hầm.
- Nhận xét nhãn: Mask vàng dừng đúng theo mép trụ nghiêng. Xe còn thấy 86,2%, người hiện trọn. Giữ cả hai và ghi nhận đối tượng bị trụ che ở đây là xe buýt.
- Cần cải thiện kịch bản: Dịch camera ngang về phía trụ để mép trụ lần lượt đi qua thân buýt và qua người, lấy ảnh ở cả hai vị trí.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe chắn ngang đường dưới kết cấu trên cao. Một bên có ghế và bụi cây, bên kia có cửa xanh. Bánh trước buýt nằm sát phần hè, người đã đi ra giữa đường.
- Nhận xét nhãn: Mask người không dính vào thân buýt tại chỗ cánh tay chồng lên dải sơn sẫm. Box xe kéo tới gương bên phải, rộng hơn phần thân chính.
- Cần cải thiện kịch bản: Lùi điểm đặt buýt khỏi phần hè cạnh cửa xanh và chuyển điểm người bắt đầu băng đến gần mép hè đó.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột giữa hầm che một mảng lớn thân buýt. Người ở ngay trước mặt cột, gần như hòa vào bóng tối dù đường cong bên phải được chiếu sáng. Cảnh khó vì cả che khuất lẫn thiếu sáng.
- Nhận xét nhãn: Mask buýt tách thành hai mảng hai bên cột, một box bao chung là hợp lý cho cùng một xe. Xe còn thấy 66%. Người có visibility 100% dù mắt thường khó nhận ra. Nên giữ cả hai.
- Cần cải thiện kịch bản: Giữ nguyên vị trí cột và tăng ánh sáng phía người trong một lượt đối chứng để tách ảnh hưởng của bóng tối khỏi che khuất hình học.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Người đang qua đường ở vạch sang đường, trước bánh trước buýt. Phía bên phải có một phần ô tô đỏ và ánh đèn chiếu trên mặt đường. Khung này thể hiện rõ vị trí người băng trong S-01.
- Nhận xét nhãn: Giữ car #6 đang ló cạnh đầu buýt, visibility 45,7%. Car #2 chỉ có 7 pixel trong box 3 × 3 px nên lọc. Mask người vẫn tách khỏi các sọc trắng.
- Cần cải thiện kịch bản: Giữ vạch sang đường và ghi thêm lúc người mới nhô ra khỏi đầu buýt để so với lúc đã thấy cả người trên vạch.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Người băng giữa đường dưới dãy dầm dài, phía sau lưng là thân buýt trắng. Đoạn đường xa bên trái vẫn lọt vào khung. Mặt đường phản sáng thành nhiều mảng.
- Nhận xét nhãn: Buýt và người có mask rõ. Car #4 ở xa bên trái có visibility 100% nhưng box chỉ 9 × 4 px, gồm 27 pixel. Nên lọc vì kích thước quá nhỏ.
- Cần cải thiện kịch bản: Đặt xe con gần camera hơn trên nhánh trái để xe vẫn hiện trọn và đủ lớn để nhận biết bằng mắt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Một mảng tường tối sát camera che phía trái buýt. Người ở trước bánh sau, quần áo gần như hòa với bóng đen, trong khi bức tường bên phải hứng một quầng sáng mạnh.
- Nhận xét nhãn: Box và mask xe bắt đầu ở mép phần xe còn nhìn thấy, visibility 79,7%. Người có box hẹp 29 × 131 px và hiện trọn theo mask. Nên giữ làm ca tương phản thấp.
- Cần cải thiện kịch bản: Thay góc chiếu đèn sang phía bánh sau trong lượt kế tiếp, giữ nguyên vị trí camera để so sánh khả năng nhìn thấy người.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Một người băng ở sát đầu buýt, người thứ hai ở hè xa bên phải trước cửa tối. Khoảng cách và tư thế khác nhau giúp phân biệt người đang ở lòng đường với người còn trên hè.
- Nhận xét nhãn: Hai mask và box tách biệt. Box người ở hè cao 92 px, nhỏ hơn người phía trước buýt (152 px) nhưng vẫn đủ rõ để giữ cả hai.
- Cần cải thiện kịch bản: Cho người trên hè tiến gần mép đường sau khi người thứ nhất đã qua đầu buýt, ghi thêm lúc hai người gần nhau trong ảnh.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Tại giao lộ, người đi ngang ngay trước bánh sau. Cột đèn sáng cạnh đầu buýt và vệt sáng trên mặt đường nổi bật hơn người mặc đồ nâu. Pha người đã lộ khỏi xe phù hợp S-01.
- Nhận xét nhãn: Trên ảnh gốc chân người khó tách khỏi bóng bánh, nhưng mask đỏ theo cả hai bàn chân và box cao 131 px. Giữ làm mẫu người hiện trọn trên nền khó phân biệt.
- Cần cải thiện kịch bản: Đổi trang phục người sang màu sáng trong một lượt chạy cùng góc máy để đối chiếu với trường hợp áo nâu trùng màu bánh.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đầu buýt áp sát tường đá có quầng đèn trắng. Người ở phía bánh trước trên vạch làn, còn dưới đuôi xe chỉ ló một dải tối. Đường vắng và hạt mưa khó thấy.
- Nhận xét nhãn: Mask người và buýt phân biệt rõ. Car #2 dưới đuôi chỉ lộ 9,4%, box 81 × 11 px. Dải này phù hợp để xem ca che nặng, nên lọc khi cần nhận diện hình dáng ô tô.
- Cần cải thiện kịch bản: Chuyển xe con phía sau lệch khỏi đuôi buýt và chụp theo ba mức lộ dần để so sánh với dải 11 px hiện tại.

## Tổng kết cả lô

### Ba vấn đề lặp lại

1. **Thiếu khoảnh khắc người vừa xuất hiện.** Cả 30 ảnh đều có người chính (#3) với visibility từ 99,9% đến 100%. Chỉ ảnh 16 và 28 có thêm một người nhìn thấy được, cả hai đều ở phía phải và gần như hiện trọn. Ảnh 24 và 27 cho thấy người rất khó nhận ra trong bóng tối, dù không bị che về mặt hình học.
2. **Bố trí buýt lặp lại, ít xe khác hiện rõ.** Sườn buýt gần như luôn nằm ngang khung, đầu hướng sang phải. Ở ảnh 02 và 30 đầu xe sát tường, còn ảnh 05 và 23 có bánh trước áp vào bó vỉa. Chỉ 10/30 ảnh có pixel mang nhãn `car`. Trong số đó, ảnh 05, 08, 26 và 30 chỉ có một ô tô rất nhỏ hoặc bị che nặng. Con số này mô tả những gì camera thấy, chưa đủ để suy ra tổng mật độ xe trên bản đồ.
3. **Mưa khó nhận biết từ ảnh tĩnh.** Trời tối và phản sáng trên đường xuất hiện nhiều lần, nhưng hạt mưa thường khó thấy. Ở ảnh 08, 22 và 24, đèn trong hầm cũng tạo phản quang mạnh. Chỉ dựa vào các vùng sáng trên mặt đường thì chưa thể xác nhận mức mưa yêu cầu của S-01.

### Tình huống còn thiếu

Thiếu chuỗi ảnh cùng một người đi từ sau đầu hoặc đuôi buýt ra làn xe, lần lượt lộ đầu, nửa thân rồi toàn thân. Cũng thiếu góc thấy đồng thời người đang ló ra và một ô tô khác hiện đủ lớn. Ảnh 04 và 14 có ô tô rõ, nhưng ở cả hai ảnh người đã hiện trọn.

### Đề xuất cho lần chạy sau

- **Ưu tiên quỹ đạo người đi bộ.** Giữ camera và xe buýt cố định, cho người đi từ phía khuất qua mép xe theo cả hai chiều. Lưu ảnh ở ba mức nhìn thấy khoảng 10–30%, 40–60% và trên 90%. Dùng mask để chọn đúng thời điểm.
- **Đổi vị trí xe theo mặt đường.** Chọn một điểm dừng sát vỉa và một giao lộ, đặt các bánh trên phần đường, rồi thử góc buýt 45° và gần 90° so với hướng camera. Cho ô tô thứ hai đi qua mép buýt và ghi cả lúc xe lộ nửa thân.
- **So sánh mưa trong cùng điều kiện.** Trên một đoạn ngoài trời, giữ nguyên góc máy, đèn và thời điểm chập tối −8°. Chạy lần lượt ở mức mưa 0, 42 và 70 để so sánh vệt mưa, độ rõ của người và phản sáng trên mặt đường trước khi chọn ảnh.

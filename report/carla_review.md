# Report review lô ảnh CARLA

- **Sinh viên thực hiện:** Nguyễn Văn Hùng · **MSSV:** `2A202603097`
- **Kịch bản đối chiếu:** `S-01 · Người băng qua đường trước xe buýt, đêm mưa` ([SCENARIO.md](../SCENARIO.md)).
- Mỗi ảnh điền đủ 3 mục; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file tổng kết cả lô.

## 01. 0043cbf5.png
![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)
![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)
- Hiện trạng: Bầu trời rất tối (gần như ban đêm dù cấu hình mặt trời -8°), mặt đường bóng ướt phản chiếu đèn pha xe ego nhưng không thấy hạt mưa hay vệt mưa rơi trong không khí. Xe buýt Fuso Rosa chắn ngang hai làn đường tại ngã tư vắng, chỉ có đúng 1 người đi bộ (`person #3`) băng qua phía trước xe buýt; không thấy xe con hay mật độ 40 xe / 20 người như S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `579x242 px`) và `person #3` (`vis=1.00`, `42x128 px`) có mask và bounding box ôm sát phần nhìn thấy, không sót đối tượng nào trong khung hình; các xe ẩn hoàn toàn sau thân xe buýt đã được đặt `bbox_xywh: null`.
- Cần cải thiện kịch bản: Tăng cường hiệu ứng hạt mưa rơi (`rain_intensity` / particle streaks), thêm xe con và người đi bộ ở làn đối diện hoặc vỉa hè hai bên, đồng thời bố trí thêm một người đi bộ bị che khuất một phần phía sau đuôi/đầu xe buýt đúng mô tả S-01.

## 02. 097fbf54.png
![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)
![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)
- Hiện trạng: Ánh sáng tối, mặt đường ướt nhưng thiếu vệt mưa. Bất hợp lý rõ nhất là xe buýt đỗ chắn ngang sát tường bê tông bên phải và tán cây bên trái vỉa hè che cắt qua phần đuôi xe buýt; toàn cảnh chỉ có `bus #1` và `person #3` đi sát đầu xe, chưa đạt mật độ giao thông của S-01.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.94`, `659x271 px`) tách chuẩn xác phần tán cây và thân cây che phía trước, `person #3` (`vis=1.00`, `48x145 px`) ôm sát cơ thể; không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Dịch vị trí spawn xe buýt ra khỏi sát mép tường chắn bên phải và tránh đặt gần cây ven đường để không tạo tình huống đỗ ngang phi thực tế; thêm ít nhất 1 xe con lộ diện rõ ở lề trái hoặc phía trước.

## 03. 1351ff43.png
![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)
![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)
- Hiện trạng: Khung cảnh ngã tư rộng với đèn tín hiệu và cầu vượt phía xa, ánh sáng tối đều, đường chỉ hơi ẩm chứ chưa thể hiện rõ mưa 42 / sương 12. Vẫn chỉ có xe buýt nằm ngang giữa giao lộ và 1 người đi bộ (`person #3`) đúng bộ đồ nâu cát quen thuộc, thiếu hẳn dòng xe cộ xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `569x240 px`) và `person #3` (`vis=1.00`, `40x120 px`) bám sát biên pixel; không phát hiện box nhiễu hay bỏ sót đối tượng.
- Cần cải thiện kịch bản: Thay đổi ngoại hình/trang phục của `person #3` (hiện lặp lại cùng 1 nhân vật ở mọi frame), kích hoạt đèn pha/đèn phanh các xe gần ngã tư và thêm xe con di chuyển ở làn cắt ngang.

## 04. 1ec8b76a.png
![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)
![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)
- Hiện trạng: Tương tự khung #02 với tường chắn bên phải và hàng cây bên trái, nhưng có thêm 1 xe con (`car #16`) đang tiến lại ở nhánh đường bên phải giúp bối cảnh hợp lý hơn. Mưa vẫn không quan sát thấy ngoài độ bóng mặt đường; `person #3` đứng sát đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.93`, `533x230 px`), `person #3` (`vis=1.00`, `44x123 px`) và `car #16` (`vis=1.00`, `129x39 px`) đều có mask sạch, box khớp khít; thân cây che đuôi xe buýt được loại khỏi mask rất chuẩn.
- Cần cải thiện kịch bản: Đưa `person #3` di chuyển từ phía sau hoặc ngang đầu xe buýt thay vì sát mép vỉa hè trái, và tăng mật độ xe lưu thông trên nhánh đường bên phải.

## 05. 2b359456.png
![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)
![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)
- Hiện trạng: Xe buýt xuất hiện ở cự ly rất gần (chiếm phần lớn chiều rộng ảnh), bên phải là quảng trường với chậu cây cảnh. Không thấy mưa rơi hay sương mù, chỉ có `person #3` đi ngang trước thân xe buýt; một xe con phía sau bị che gần như hoàn toàn chỉ còn vệt gầm xe.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `713x316 px`) và `person #3` (`vis=1.00`, `46x156 px`) chuẩn; tuy nhiên `car #4` chỉ lộ một dải gầm siêu mảnh `77x5 px` với `vis=0.01` dưới bụng xe buýt, gây nhiễu nặng cho bộ dữ liệu phát hiện đối tượng và nên lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_visible >= 0.15` và `min_area` theo tỷ lệ khung hình để loại bỏ `car #4`, đồng thời tăng khoảng cách camera–xe buýt lên đúng 12–15 m ở các góc rộng.

## 06. 316d1bd3.png
![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)
![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)
- Hiện trạng: Đoạn đường tối giữa tường chắn bên trái và nhà dân bên phải, ánh đèn đường yếu, mặt đường phản chiếu nhẹ nhưng thiếu hạt mưa. Kịch bản vẫn lặp lại đúng 1 xe buýt nằm ngang và 1 người đi bộ (`person #3`) phía trước, hoàn toàn không thấy xe con hay người đi bộ khác.
- Nhận xét nhãn: Hai nhãn `bus #1` (`vis=0.98`, `628x255 px`) và `person #3` (`vis=1.00`, `44x138 px`) ôm khít vật thể, gương chiếu hậu của xe buýt được bao gọn trong box.
- Cần cải thiện kịch bản: Giảm độ tối tổng thể (đưa góc mặt trời từ -8° về -3° đến -5° cho đúng chập tối) và bổ sung người đi bộ phụ đứng chờ bên vỉa hè phải hoặc khuất sau xe buýt.

## 07. 3c3a5540.png
![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)
![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)
- Hiện trạng: Giao lộ có `car #12` ở mép trái giúp khung cảnh bớt đơn điệu, mặt đường ướt phản chiếu đèn hậu đỏ dưới gầm xe buýt nhưng không có vệt mưa. Xe buýt vẫn chắn ngang cả hai làn, `person #3` đi ngang trước xe buýt, còn `car #7` nằm khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, `207x71 px`) gán chuẩn. Riêng `car #7` (`vis=0.18`, `82x18 px`) chỉ thấy phần gầm và gờ bánh dưới bụng xe buýt nên có thể cân nhắc lọc bỏ nếu yêu cầu nhận diện thân xe rõ ràng.
- Cần cải thiện kịch bản: Cho `car #7` lệch ra phía sau đuôi hoặc mũi xe buýt (~50% thân xe lộ ra) để tạo ca che khuất hữu ích hơn thay vì chỉ lộ dải gầm 18 px.

## 08. 40394169.png
![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)
![nhãn 40394169.png](../labels_carla/overlay/40394169.png)
- Hiện trạng: Ảnh được chụp BÊN TRONG HẦM ĐƯỜNG BỘ (tường gạch men trắng bên phải, trụ bê tông bên trái, đèn trần chiếu sáng), hoàn toàn sai lệch với kịch bản S-01 "đêm mưa ngoài trời" và gây phi thực tế khi mặt sàn trong hầm ướt bóng như vừa mưa. Xe buýt nằm ngang chắn kín lòng hầm giữa trụ và tường.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `606x260 px`) và `person #3` (`vis=1.00`, `49x138 px`) ôm sát, nhưng `car #2` (`vis=0.03`, `38x9 px`) là một mẩu gầm xe bé xíu lọt dưới đuôi xe buýt cần phải lọc bỏ hoàn toàn.
- Cần cải thiện kịch bản: Loại bỏ các waypoint nằm trong hầm (tunnel) trên bản đồ Town03 khi sinh kịch bản mưa S-01, và thêm bộ lọc `visibility >= 0.15` để xóa `car #2`.

## 09. 4cdef839.png
![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)
![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)
- Hiện trạng: Khu phố tối với tòa nhà gắn nhiều cục nóng điều hòa bên phải, đường hơi ẩm, không thấy hạt mưa. Xe buýt quay ngang chắn toàn bộ mặt đường sát lề phải, `person #3` bước ngang phần đầu xe; không có xe khác hay người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `614x275 px`) và `person #3` (`vis=1.00`, `43x133 px`) có mask chính xác từng chi tiết nhỏ (kể cả gương xe buýt); không bị thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Điều chỉnh góc đặt xe buýt (nghiêng 30–60° hoặc đang dừng trả khách sát lề phải) để tự nhiên hơn thay vì vuông góc 90° chắn cả đường, và bổ sung thêm phương tiện khác.

## 10. 506e3c94.png
![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)
![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)
- Hiện trạng: Khúc cua khu dân cư thưa thớt, ánh đèn pha ego rọi thẳng vào hông xe buýt, mặt đường hơi ướt nhưng thiếu mưa và sương mù. Vẫn chỉ có `bus #1` và `person #3` (cùng 1 mẫu nhân vật), chỉ số `3 hidden` cho thấy mật độ phương tiện trên đoạn đường này cực thấp.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `604x255 px`) và `person #3` (`vis=1.00`, `45x129 px`) đều chuẩn xác, không bị lẹm vào nền đường.
- Cần cải thiện kịch bản: Bố trí thêm người đi bộ thứ hai đang lấp ló từ phía sau đuôi xe buýt (nhiều frame hiện chỉ có 1 người đứng phía trước), và tăng mật độ xe chạy tự do gần khu vực spawn.

## 11. 5b7d2bfe.png
![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)
![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)
- Hiện trạng: Đường rộng có hàng rào gạch bên phải và cây lá vàng, ánh sáng khá mờ nhưng không thấy hạt mưa rơi. Chỉ có đúng 2 vật thể nhìn thấy (`bus #1`, `person #3`) và chỉ 1 vật thể ẩn, phản ánh mật độ giao thông quá thưa so với yêu cầu 40 xe / 20 người.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, `544x239 px`) và `person #3` (`vis=1.00`, `38x115 px`) rất sạch, ôm sát chân và đầu người đi bộ.
- Cần cải thiện kịch bản: Kiểm soát bán kính spawn traffic quanh xe ego (ví dụ trong bán kính 60–80 m) để đảm bảo luôn có nhiều xe và người đi bộ xuất hiện trong tầm nhìn camera thay vì phân tán toàn bản đồ Town03.

## 12. 6274601d.png
![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)
![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)
- Hiện trạng: Xe buýt ở cự ly rất gần (`680x302 px`), đầu xe sát khu chung cư bên phải, `person #3` đi ngang trước bánh sau xe buýt. Mưa không hiển thị rõ trên khung hình; đèn đường tạo bóng nhẹ trên mặt đường nhưng thiếu các yếu tố thời tiết xấu thực sự (giọt nước bám kính, vệt mưa).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `52x146 px`) được gán chính xác; toàn bộ 34 vật thể khác trên bản đồ đều bị che hoặc ngoài khung nhìn.
- Cần cải thiện kịch bản: Giữ khoảng cách tối thiểu từ camera đến xe buýt (10–14 m) và thêm hiệu ứng giọt mưa/sương nhẹ để phù hợp camera dashcam trong đêm mưa.

## 13. 659549ba.png
![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)
![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)
- Hiện trạng: Bối cảnh đoạn đường có tường chắn bê tông bên phải lặp lại rất giống khung #02 và #04. Mũi xe buýt gần như chạm sát tường chắn bên phải, không tự nhiên; ngoài `person #3` đi trước xe buýt, có một góc nhỏ xe con ló ở đuôi trái xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) đạt chuẩn. `car #17` (`vis=0.27`, `23x29 px`) chỉ lộ góc đầu xe nhỏ sau đuôi xe buýt (tạm chấp nhận nếu giữ ngưỡng min_area 400 px²), còn `car #2` (`vis=0.03`, `80x6 px`) là dải gầm nhiễu dưới xe buýt cần lọc bỏ.
- Cần cải thiện kịch bản: Không sinh kịch bản tại cùng đoạn đường tường bê tông lặp lại nhiều lần; đẩy `car #17` dịch sang trái để tăng độ rõ và lọc bỏ `car #2`.

## 14. 6b3f55f3.png
![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)
![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)
- Hiện trạng: Bối cảnh giao lộ ban đêm với độ ướt mặt đường rõ hơn, có thêm `car #14` chạy ngang bên phải khá cân đối so với kịch bản S-01. Tuy vậy vệt mưa rơi vẫn chưa thấy, và vẫn chỉ có đúng 1 người đi bộ `person #3` ở trạng thái không bị che khuất.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`, `48x140 px`) và `car #14` (`vis=0.97`, `181x59 px`) có mask phân vùng và box sát khít, không lỗi chồng lấn.
- Cần cải thiện kịch bản: Duy trì tỷ lệ cảnh giao lộ tương tự như khung này nhưng thêm 1 người đi bộ khuất một phần phía sau mũi xe buýt hoặc từ vỉa hè trái bước ra.

## 15. 72f550e0.png
![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)
![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)
- Hiện trạng: Tiếp tục lặp lại đúng đoạn đường có tường chắn bê tông phải và dải phân cách xám trái như các ảnh #02, #13 (độ đa dạng nền rất thấp). `person #3` đi qua sát mũi xe buýt bên phải; không có mưa rơi rõ rệt và không có xe con nào hiển thị dù `41 hidden`.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `564x230 px`) và `person #3` (`vis=1.00`, `38x122 px`) được gán chính xác phần nhìn thấy, không sót nhãn.
- Cần cải thiện kịch bản: Ràng buộc khoảng cách tối thiểu giữa các vị trí lấy mẫu frame trên Town03 để tránh lặp lại cùng 1 đoạn đường tường chắn xám nhiều lần trong 30 ảnh.

## 16. 8a6f0943.png
![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)
![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)
- Hiện trạng: Khung cảnh khá tự nhiên hơn nhờ có vỉa hè, ghế đá, hàng cây và thêm người đi bộ thứ hai (`person #7` mặc áo sát nách đứng bên phải), tăng tính đa dạng nhân vật. Tuy nhiên cả hai người đều lộ 100%, không có mưa rơi rõ và không có xe con.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`, `53x187 px`) đều có box và mask cực kỳ sát, tách biệt rõ ràng dù `person #7` đứng sát gương chiếu hậu xe buýt.
- Cần cải thiện kịch bản: Cho `person #7` bước xuống lòng đường từ phía sau mũi xe buýt (tạo ca che khuất một phần) và bổ sung thêm xe con ở làn đối diện.

## 17. 8ebd5b5d.png
![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)
![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)
- Hiện trạng: Đường rất tối, bên phải là tường gạch và xa bên trái là cầu vượt thép. Không thấy vệt mưa; `person #3` đi ngang trước bánh sau xe buýt, toàn khung chỉ có 2 vật thể và chỉ 1 vật thể ẩn (mật độ quá thấp).
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `656x298 px`) và `person #3` (`vis=1.00`, `53x148 px`) đều chuẩn xác, không bị nhầm lẫn bóng đổ dưới mặt đường thành mask.
- Cần cải thiện kịch bản: Bổ sung đèn đường/đèn xe khác để cảnh không quá tối bệt, đồng thời tăng số lượng xe và người đi bộ xung quanh khu vực cầu vượt.

## 18. 96ed17c4.png
![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)
![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)
- Hiện trạng: Xe buýt chiếm khung hình rất lớn (`726x292 px`) chắn ngang đường giữa khu dân cư hàng rào gỗ trắng. Vẫn thiếu hạt mưa trong không khí, thiếu sương mù và thiếu các phương tiện khác tham gia giao thông.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, `52x163 px`) ôm khít vật thể, không phát hiện lỗi cắt xén hay thiếu nhãn.
- Cần cải thiện kịch bản: Đưa camera lùi xa hơn chút (~12 m), bật đèn pha/đèn sương mù của xe buýt và tăng `rain` lên mức 70–85 kèm post-process hạt mưa để phân biệt rõ với trời khô.

## 19. 9aa52ae6.png
![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)
![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)
- Hiện trạng: Ngã tư rộng có đèn tín hiệu giao thông nhưng hoàn toàn vắng xe cộ (`4 hidden`), xe buýt đỗ chắn ngang giữa vạch dừng, `person #3` đi ở góc nghiêng hẹp phía trước cửa xe buýt. Mưa vẫn hầu như không nhìn thấy ngoài mặt đường bóng nhẹ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, `27x126 px`) được gán chính xác theo dáng người đi thẳng nghiêng; không có box nhiễu.
- Cần cải thiện kịch bản: Bổ sung các xe đang dừng chờ đèn đỏ ở hai hướng ngã tư và tăng hiệu ứng sương mù (`fog=25–35`) để thử thách bộ nhận diện trong điều kiện tầm nhìn hạn chế.

## 20. a126bc19.png
![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)
![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)
- Hiện trạng: Bối cảnh dưới gầm cầu vượt thép (có dầm thép phía trên và trụ cầu bê tông lớn sát đầu xe buýt bên phải). Việc xe buýt đỗ ngang ngay sát trụ cầu tạo cảm giác va chạm/phi thực tế; mưa trong gầm cầu cũng không rõ ràng.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `594x258 px`) và `person #3` (`vis=1.00`, `41x128 px`) bám sát đối tượng, gương chiếu hậu bên phải nằm gọn trước trụ cầu.
- Cần cải thiện kịch bản: Kiểm tra vùng an toàn quanh trụ cầu vượt khi đặt xe buýt (tránh spawn đầu/đuôi xe buýt dính vào cột cầu), hoặc tận dụng trụ cầu để đặt người đi bộ ló ra từ sau trụ cầu có chủ đích.

## 21. a3cc7d29.png
![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)
![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)
- Hiện trạng: Giao lộ dưới cầu vượt có `car #4` bị xe buýt che một phần phía bên trái — khá đúng ý đồ ca che khuất của S-01. Tuy nhiên trời không thấy hạt mưa, mặt đường chỉ ẩm nhẹ và `person #3` vẫn hoàn toàn không bị che khuất.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, `129x77 px`) gán rất tốt. Nhưng `car #2` (`vis=0.00`, `6x2 px`) chỉ là một chấm nhiễu 6×2 px ở mép lốp sau xe buýt, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Thiết lập bộ lọc hậu kỳ loại toàn bộ box có `visibility < 0.1` hoặc kích thước `< 20x20 px` (`car #2`), giữ nguyên các ca che khuất trung bình như `car #4` (`vis=0.58`).

## 22. aa16401a.png
![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)
![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)
- Hiện trạng: Ảnh tiếp tục bị spawn BÊN TRONG ĐƯỜNG HẦM (giống #08), tường gạch trắng bên phải, trụ hầm lớn bên trái che mất đuôi xe buýt. Bối cảnh trong hầm kín không phù hợp với kịch bản S-01 ngoài trời đêm mưa, mặt đường hầm ướt bóng gây bất hợp lý vật lý.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.86`, `552x249 px`) cắt dọc theo cạnh trụ hầm bên trái rất chính xác; `person #3` (`vis=1.00`, `44x137 px`) không lỗi.
- Cần cải thiện kịch bản: Chặn tọa độ spawn thuộc đường hầm trên bản đồ Town03 đối với mọi kịch bản có tham số mưa (`rain > 0`).

## 23. b5167bd2.png
![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)
![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)
- Hiện trạng: Dưới gầm cầu vượt thép, bên trái có ghế đá và hàng rào cây, xe buýt nằm ngang gần hết chiều ngang ảnh, `person #3` đi ở chính giữa phía trước xe buýt. Không thấy mưa, không có xe con hay người đi bộ phụ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `683x282 px`) và `person #3` (`vis=1.00`, `49x153 px`) sạch sẽ, mask không bị lem sang khung dầm cầu phía trên.
- Cần cải thiện kịch bản: Thêm ít nhất 1–2 xe lưu thông trên làn đối diện dưới cầu vượt và thêm người đi bộ thứ hai ở nửa bên kia xe buýt.

## 24. ba18d40f.png
![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)
![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)
- Hiện trạng: Ảnh lỗi nặng về bố cục trong đường hầm: một trụ bê tông hầm khổng lồ nằm chắn ngay giữa camera và xe buýt, cắt đôi thân xe buýt thành hai mảng rời rạc, đồng thời sai hoàn toàn kịch bản "đêm mưa ngoài trời" của S-01. `person #3` đi ngay trước trụ bê tông tối.
- Nhận xét nhãn: Về mặt kỹ thuật phân vùng, mask của `bus #1` (`vis=0.66`, `628x274 px`) tách được hai phần thân xe hai bên trụ cầu khá ấn tượng, `person #3` (`vis=1.00`) sát nét; nhưng bounding box `bus #1` bị kéo dài qua cả trụ bê tông lớn gây khó cho detector 2D thông thường.
- Cần cải thiện kịch bản: Loại bỏ toàn bộ frame trong hầm có cột chắn tầm nhìn ở cự ly gần, chỉ giữ kịch bản ngoài trời đúng đặc tả S-01.

## 25. cac46a37.png
![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)
![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)
- Hiện trạng: Khung cảnh khá hợp lý tại ngã tư có vạch kẻ sang đường rõ ở tiền cảnh, trời tối và đường ướt, `person #3` bước ngang trước đầu xe buýt và có `car #6` ló ra ở phía mũi xe buýt bên phải. Tuy nhiên vẫn thiếu hạt mưa rơi và xe cộ ở hướng đối diện.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`, `33x117 px`) và `car #6` (`vis=0.46`, `57x36 px`) gán tốt. Ngược lại `car #2` (`vis=0.00`, `3x3 px`) chỉ là 1 điểm ảnh nhiễu nhỏ xíu ở gờ bánh sau xe buýt, cần phải xóa bỏ.
- Cần cải thiện kịch bản: Giữ mẫu bố cục tại vạch sang đường như ảnh này, lọc bỏ `car #2` bằng ngưỡng diện tích/visibility và tăng cường hiệu ứng mưa + sương mù.

## 26. d5f2d73a.png
![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)
![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)
- Hiện trạng: Dưới gầm cầu vượt thép (cùng khu vực với #20), xe buýt chắn ngang làn đường, `person #3` đi qua giữa thân xe. Phía xa bên trái dưới cầu vượt có 1 xe con rất nhỏ, thiếu mật độ giao thông và không thấy mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `654x279 px`) và `person #3` (`vis=1.00`, `48x146 px`) chuẩn. Riêng `car #4` (`vis=1.00`, `9x4 px`) ở quá xa nên diện tích chỉ đạt `36 px²` (kích thước `9x4 px`, nhỏ hơn nhiều ngưỡng 20×20 px), nên lọc bỏ khỏi nhãn huấn luyện.
- Cần cải thiện kịch bản: Bổ sung lọc `min_area_px2 >= 400` (`20x20 px`) đối với cả vật thể `vis=1.00` ở quá xa, và tăng mật độ xe ở tầm trung 15–30 m.

## 27. dc597ecd.png
![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)
![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)
- Hiện trạng: Tiếp tục rơi vào đường dẫn xuống hầm tối mù, bức tường đen bên trái chiếm gần 1/3 khung hình và che mất phần đuôi xe buýt, mặt đường bóng láng bất hợp lý trong hầm. `person #3` đi sát mép tường tối bên trái.
- Nhận xét nhãn: `bus #1` (`vis=0.80`, `492x243 px`) và `person #3` (`vis=1.00`, `29x131 px`) bám sát phần nhìn thấy sau tường chắn, không có nhãn rác.
- Cần cải thiện kịch bản: Cấm spawn kịch bản tại các đường dốc vào hầm (tunnel ramp) và điều chỉnh camera pitch/vị trí để tránh tường chắn tối che kín một phía khung hình.

## 28. e04b23dc.png
![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)
![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)
- Hiện trạng: Khu phố chung cư tối (gần giống #12), có thêm người đi bộ thứ hai (`person #29` mặc áo sơ mi kẻ đứng bên vỉa hè phải) bên cạnh `person #3` phía trước đầu xe buýt. Thiếu hạt mưa rơi và các xe ô tô khác lưu thông xung quanh.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`, `53x152 px`) và `person #29` (`vis=1.00`, `40x92 px`) đều có mask và box ôm sát, rõ ràng.
- Cần cải thiện kịch bản: Cho `person #29` di chuyển gần mép đường hoặc băng qua phía sau đuôi xe buýt để tạo ca che khuất thực sự, đồng thời bổ sung xe con ở làn đối diện.

## 29. e2d4c819.png
![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)
![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)
- Hiện trạng: Ngã tư đèn đỏ ban đêm, đầu xe buýt đỗ sát sạt cột đèn tín hiệu trên vỉa hè phải trông thiếu tự nhiên. Mặt đường chỉ hơi phản chiếu đèn, không thấy mưa rơi; chỉ có đúng 2 vật thể (`bus #1` và `person #3`) và không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `598x245 px`) và `person #3` (`vis=1.00`, `40x131 px`) được gán chính xác, tách sạch thân cột đèn trắng sát mũi xe buýt.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn giữa xe buýt và các cột đèn tín hiệu ở ngã tư, bổ sung thêm xe dừng đèn đỏ và hiệu ứng mưa/ánh đèn nhòe.

## 30. f49a4e3a.png
![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)
![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)
- Hiện trạng: Nền đường có tường bê tông phải lặp lại giống hệt #02, #13, #15; xe buýt đỗ ngang đường hướng thẳng mũi vào tường chắn. Ngoài `person #3` đi gần đầu xe, chỉ thấy một dải gầm mảnh của `car #2` phía dưới đuôi xe buýt; thiếu hẳn mưa rơi và lưu lượng xe cộ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) gán chuẩn; `car #2` (`vis=0.09`, `81x11 px`) chỉ lộ phần gầm dưới bánh sau xe buýt, nên lọc bỏ để tránh mô hình học sai đặc trưng ô tô.
- Cần cải thiện kịch bản: Lọc `visibility < 0.15`, đa dạng hóa bản đồ/vị trí đường phố thay vì lặp lại đoạn tường bê tông này, và tăng mật độ xe + người đa dạng hơn.

## Tổng kết cả lô
- 3 vấn đề lặp lại nhiều nhất:
  1. **Mưa và chập tối chưa đạt mô tả S-01:** Dù cấu hình `mưa 42, mây 66, sương 12, mặt trời -8°`, hầu hết ảnh chỉ tạo mặt đường bóng ướt mà hoàn toàn **thiếu hạt mưa rơi (rain streaks)** hay giọt nước trên kính chắn gió, ánh sáng bị tối bệt như ban đêm. Đặc biệt có tới 5/30 ảnh (`40394169`, `aa16401a`, `ba18d40f`, `dc597ecd` trong hầm và `a126bc19` dưới cầu vượt) bị spawn trong đường hầm có mặt đường ướt bóng rất phi thực tế.
  2. **Độ đa dạng cảnh quan, nhân vật và mật độ cực thấp:** Toàn bộ 30 ảnh đều dùng đúng 1 chiếc xe buýt `CARLA` Fuso Rosa đỗ chắn ngang vuông góc giữa đường (nhiều ảnh mũi xe đâm sát tường bê tông như `097fbf54`, `659549ba`, `72f550e0`, `f49a4e3a`), cùng đúng 1 mẫu người đi bộ chính `person #3` mặc bộ đồ nâu cát đi ngang không bị che khuất (`vis=1.00`). Dù cấu hình cho phép tối đa 40 xe và 20 người, hầu hết frame chỉ thấy 2–3 vật thể.
  3. **Nhiễu nhãn ở các xe bị che gần hết hoặc ở quá xa:** Một số frame sinh ra box `car` siêu nhỏ/mảnh chỉ lộ vài pixel gầm xe dưới bụng xe buýt (`car #2` trong `a3cc7d29` chỉ `6x2 px`, `cac46a37` chỉ `3x3 px`, `40394169` `38x9 px`, `car #4` trong `2b359456` `77x5 px`, `f49a4e3a` `81x11 px`) hoặc xe ở xa (`car #4` trong `d5f2d73a` chỉ `9x4 px` nhưng `vis=1.00`). Các box này cần được lọc bằng ngưỡng `min_area_px2` và `min_visible`.
- Tình huống còn thiếu:
  - **Người đi bộ bị che khuất thật sự phía sau xe buýt (`occluded`)** bước bất ngờ ra lòng đường (hiện 100% `person #3` đều có `vis=1.00`, đứng lộ hoàn toàn phía trước xe buýt; chỉ có 2 ảnh `8a6f0943` và `e04b23dc` thêm 1 người đứng yên trên vỉa hè).
  - **Bối cảnh đường phố Việt Nam và phương tiện hai bánh:** Thiếu hoàn toàn xe máy, xe đạp, ngõ hẹp, giờ tan tầm đông đúc, sương mù dày đặc hay ánh nắng gắt ngược sáng (đây là lý do cần bổ sung bộ 20 ảnh AI theo 5 nhóm `G1..G5`).
  - **Trẻ em băng qua đường** và cảnh mưa lớn ban đêm với ánh đèn pha xe ngược chiều gây lóa trên kính lái có cần gạt nước.
- Đề xuất kịch bản cho lần chạy sau:
  - **Lọc hình học & vị trí spawn:** Cấm spawn trong đường hầm (`tunnel`) và kiểm tra khoảng cách tối thiểu tới tường chắn/cột cầu/cây ven đường; buộc khoảng cách tối thiểu giữa các frame để không lặp lại đoạn tường bê tông Town03.
  - **Điều chỉnh kịch bản & tham số S-01:** Đưa `sun_altitude` từ `-8°` lên `-3° ~ -5°` (hoặc thêm biến thể ban ngày/ngược sáng), tăng `rain=70..85`, `fog=20..35`, bật hiệu ứng hạt mưa + đèn pha các xe; xoay xe buýt lệch góc tự nhiên (20–45° hoặc đỗ sát trạm bên phải) và thêm kịch bản người đi bộ (gồm cả trẻ em) bước ra từ sau đuôi/mũi xe buýt với `visibility` khoảng `0.35–0.75`.
  - **Chuẩn hóa hậu kỳ nhãn:** Kích hoạt bộ lọc `min_area_px2 >= 400` (`20x20 px`) và `min_visible >= 0.15` trên tất cả lớp `person`, `car`, `bus` để loại bỏ các mảnh gầm xe 3×3 px hay xe xa 9×4 px.

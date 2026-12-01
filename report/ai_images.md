# Ảnh sinh bằng AI

## Bộ ảnh giữ lại

Đã sinh **20 ảnh**, giữ cả 20 và loại 0. Mỗi nhóm có 4 ảnh nhìn từ trong ô tô. DreaminaAI tạo 16 ảnh G1–G4 ở định dạng JPEG 1920 × 1080. Gemini tạo 4 ảnh G5 ở định dạng PNG 2752 × 1536. [Thư mục ảnh](../ai_images/)

## Kết quả theo kịch bản

| Nhóm | Kết quả quan sát trên 4 ảnh | Ví dụ |
|---|---|---|
| G1 · Trẻ em và xe buýt | Xe buýt nằm bên phải trong cả bốn ảnh. Trẻ đang bước hoặc chạy ra đường và đã thấy gần như toàn thân. Ảnh 03 cho thấy trẻ ở cạnh đuôi xe, trong khi prompt yêu cầu trẻ xuất hiện ở góc đầu xe. Bộ ảnh còn thiếu khoảnh khắc chỉ đầu hoặc vai trẻ ló ra. Một khung hình cũng chưa đủ xác nhận xe đang đỗ theo kịch bản của đề. | [Trẻ sát đuôi xe buýt](../ai_images/gt1_03.jpeg) |
| G2 · Đêm mưa | Thấy giọt nước trên kính, bóng người băng đường và vệt đèn trắng, đỏ phản xuống mặt nhựa. Ở ảnh thứ hai, cần gạt nước cắt ngang tầm nhìn. Dáng chạy và vị trí xe buýt bên phải khá giống nhau giữa các ảnh. | [Người qua đường dưới mưa](../ai_images/gt2_02.jpeg) |
| G3 · Ngõ hẹp ban ngày | Ô tô đỗ sát mép ngõ, xe máy xếp dọc hai bên, người đi bộ và người lái xe dùng chung lối ở giữa. Trong ảnh thứ ba, người đi bộ gần camera hiện rõ trong khi các đối tượng ở sâu trong ngõ nhỏ và chồng lên nhau. | [Người đi bộ giữa ngõ](../ai_images/gt3_03.jpeg) |
| G4 · Sương mù và ngược sáng | Hai ảnh đầu có sương dày làm mờ người và xe ở xa. Hai ảnh sau có nắng chiếu thẳng vào camera, người băng đường hiện thành bóng tối và đổ bóng dài. Hai điều kiện đều làm mất chi tiết, nhưng đường viền người trong ảnh ngược sáng rõ hơn. | [Sương mù](../ai_images/gt4_02.jpeg) · [Ngược sáng](../ai_images/gt4_03.jpeg) |
| G5 · Giờ tan tầm | Xe buýt, ô tô và nhiều người đi xe máy chen nhau trước kính lái. Cảnh có nhiều mức che khuất. Ảnh thứ hai và thứ ba có bố cục rất gần nhau, từ vị trí các xe buýt đến dãy cửa hàng hai bên. | [Ảnh thứ hai](../ai_images/gt5_02.png) · [Ảnh thứ ba](../ai_images/gt5_03.png) |

## Prompt đã sử dụng

Generate realistic automotive front-camera images for an autonomous driving dataset, covering the following five challenging traffic scenarios in Vietnam. Generate each scenario as a separate image, not a collage.

**Scenario 1 – Sudden Child Crossing from Behind an Occlusion:** A passenger car is traveling in the left lane, extremely close alongside a large city bus traveling in the same direction in the right lane. As the ego vehicle approaches the front end of the bus, a young child suddenly emerges from the front corner of the bus, running from right to left directly into the ego vehicle's driving path. The bus obstructs the camera's view of the child until the last moment, creating an imminent collision risk. Capture the moment immediately before emergency braking, during natural daylight.

**Scenario 2 – Nighttime Heavy Rain and Pedestrian Crossing:** A passenger car is traveling on an urban road at night during heavy rain. A pedestrian wearing dark clothing suddenly crosses the road directly in front of the ego vehicle. Heavy rainfall, wet asphalt, reflections of streetlights and vehicle headlights, raindrops on the windshield, reduced visibility, low contrast, realistic headlight illumination, and sensor noise make pedestrian detection particularly challenging.

**Scenario 3 – Crowded Narrow Alley During Daytime:** A passenger car is slowly navigating a narrow residential alley in Hanoi, Vietnam, surrounded by closely spaced buildings, local shops, and residential entrances. Numerous parked motorcycles, scooters, and cars occupy both sides of the alley, significantly reducing the available driving space. Multiple pedestrians are walking in different directions, some partially occluded by parked vehicles. A motorcyclist is approaching from the opposite direction. The environment features limited maneuvering space, multiple blind spots, and short distances between surrounding objects.

**Scenario 4 – Dense Fog or Extreme Backlighting:** A passenger car is traveling on a road under severely reduced visibility caused by either dense morning fog or intense direct sunlight. In foggy conditions, vehicles, pedestrians, and motorcyclists appear as faint silhouettes, with road markings gradually disappearing into the distance. In backlighting conditions, the vehicle is driving directly toward the low-positioned sun, causing intense glare, lens flare, sensor saturation, and overexposed regions. Pedestrians and vehicles become dark silhouettes against the bright background, making object detection and depth estimation difficult.

**Scenario 5 – Dense Rush-Hour Traffic:** A passenger car is driving slowly through extremely congested rush-hour traffic in Hanoi, Vietnam, during late afternoon. The road is densely packed with motorcycles, scooters, passenger cars, buses, and delivery vehicles. Motorcyclists squeeze through narrow gaps between cars, frequently change lanes, and move extremely close to the ego vehicle. Pedestrians attempt to cross between congested vehicles. Multiple objects overlap and partially occlude one another at different distances. A motorcycle suddenly cuts across the ego vehicle's driving path, creating a complex and unpredictable traffic environment.

## Lỗi và hạn chế

**Chất lượng ảnh.** Hạn chế dễ thấy nhất là sự lặp lại trong cùng nhóm. Ở G2, người thường sải bước trước xe buýt bên phải, dù vị trí đèn và giọt mưa thay đổi. Ở G5, hai ảnh gần trùng bố cục nên việc giữ cả hai làm tăng số lượng nhiều hơn mức đa dạng cảnh. Dấu công cụ ở cùng vị trí trong 16 ảnh đầu cũng là một chi tiết lặp ngoài nội dung giao thông.

**Kết quả rà nhãn.** Tệp nộp có 341 box cho 20 ảnh, gồm 234 `person`, 84 `car` và 23 `bus`. Có 183 box bật `occluded`. Trong bốn ảnh giờ tan tầm, số box `person` lần lượt là 41, 44, 42 và 39. Ở hậu cảnh G5, nhiều người chỉ lộ đầu hoặc vai, nên đường bao khó xác định hơn so với các đối tượng ở tiền cảnh. [Tệp nhãn](../ai_images/boxes.xml)

Trong ảnh sương mù G4 số 02, người đi bộ bên trái và người lái xe máy bên phải có hai box `person` riêng. Với người lái xe, box bao phần cơ thể thấy được, chừa bánh xe ở ngoài. Người chạy qua đường ở ảnh đêm mưa G2 số 01 cũng có box riêng với xe buýt ở bên phải. [Đối chiếu G4](../ai_images/gt4_02.jpeg) · [Đối chiếu G2](../ai_images/gt2_01.jpeg)

## So với 30 ảnh CARLA

**Ảnh AI bổ sung độ đa dạng của bối cảnh.** G1 có trẻ nhỏ, G3 có người và xe máy đi chung ngõ, G5 có nhiều lớp phương tiện che nhau. Ở G2, giọt nước trên kính và cần gạt giúp nhận biết trời đang mưa ngay cả khi chỉ xem một ảnh. Trong lô CARLA, dấu hiệu thường thấy là mặt đường phản sáng. Cả hai lô vẫn thiếu thời điểm người mới ló ra từ sau buýt. Trong CARLA, người chính hiện ít nhất 99,9% ở cả 30 ảnh. Trong G1, cả bốn ảnh đều đã thấy gần trọn người. [Báo cáo CARLA](carla_review.md)

**CARLA có lợi thế khi cần đo mức che khuất.** Mỗi đối tượng có mask, box và tỉ lệ nhìn thấy từ mô phỏng. Chẳng hạn, ở ảnh CARLA 24, cột hầm che phần giữa xe buýt, còn người đứng trong bóng tối vẫn hiện trọn theo mask. Với bộ AI, box và cờ `occluded` cho biết người gán nhãn nhận thấy vật bị che, nhưng chưa cho biết bao nhiêu phần cơ thể còn nhìn thấy. Bộ AI phù hợp để bổ sung cảnh giao thông đa dạng với người đi bộ, xe hai bánh và nhiều mức che khuất. [Ảnh CARLA 24](../labels_carla/overlay/ba18d40f.png)

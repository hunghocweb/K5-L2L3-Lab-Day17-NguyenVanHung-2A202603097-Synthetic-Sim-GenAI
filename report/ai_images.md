# Ảnh sinh bằng AI

- **Sinh viên thực hiện:** Nguyễn Văn Hùng · **MSSV:** `2A202603097`
- **Model / công cụ:** Google Gemini (tính năng tạo ảnh trên Gemini, xuất ảnh tỷ lệ 16:9 độ phân giải `1408×768 px`, định dạng PNG), sau đó đặt tên lại theo chuẩn 5 nhóm (`g1_01.png` → `g5_04.png`) và gán nhãn CVAT 1.1 XML (`ai_images/boxes.xml`) theo đúng quy chuẩn lớp `person`, `car`, `bus` của `simkit/labels.py`.
- **Prompt (ghi các prompt đã dùng):**
  Để AI tạo ảnh hiểu chính xác bối cảnh Việt Nam và tái tạo đúng chất lượng góc nhìn từ camera hành trình (dashcam) thay vì ảnh nghệ thuật quá sắc nét, mỗi prompt được viết theo cấu trúc chuẩn: `[Góc máy & Thiết bị] + [Bối cảnh không gian & Thời gian] + [Chủ thể & Hành động nguy hiểm] + [Môi trường xung quanh] + [Hiệu ứng quang học & Chất lượng cảm biến]`.

  - **Nhóm G1: Trẻ em xuất hiện từ sau xe buýt đang đỗ (Điểm mù giao thông)**
    - **G1.1 (`g1_01.png` — Nắng gắt ban ngày, trẻ chạy bất ngờ):**
      > `POV dashcam footage from inside a car windshield, 140-degree wide-angle lens with slight barrel distortion, a residential street in Vietnam under harsh midday sunlight. A blue and yellow city bus is parked on the right curb, blocking the view. Suddenly, a 7-year-old Vietnamese boy in casual shorts and t-shirt steps out abruptly from behind the front of the parked bus onto the asphalt road. Several scooters and motorbikes are passing by in the left lane. Strong harsh shadows, slight motion blur on the moving child, visible windshield reflection, digital timestamp in the corner, raw unedited dashcam quality.`
    - **G1.2 (`g1_02.png` — Giờ tan học buổi chiều, học sinh mặc đồng phục):**
      > `Front windshield dashcam photo, wide-angle view of a busy school zone street in Hanoi during late afternoon. A large public transit bus is stopped at a bus stop, partially obscuring the sidewalk. A young Vietnamese schoolgirl wearing a white uniform shirt and red scarf walks out blindly from behind the parked bus into the traffic lane. Parents on motorbikes waiting nearby, tangled overhead electrical wires, Vietnamese shop signs in the background. Warm golden hour lighting, slight lens glare, authentic low-dynamic-range dashcam sensor look.`
    - **G1.3 (`g1_03.png` — Trời âm u, trẻ đuổi theo bóng từ sau xe khách):**
      > `Dashcam video frame capture, narrow two-lane neighborhood road in Vietnam on an overcast, gloomy day. A white 16-seater minibus is parked awkwardly on the side of the road. A small child suddenly dashes out from behind the rear of the parked minibus chasing a rolling plastic ball, creating an immediate collision hazard. Flat diffused lighting, realistic street potholes and faded road markings, slight camera vibration blur, grainy CCTV-style dashcam texture.`
    - **G1.4 (`g1_04.png` — Trạm dừng xe buýt ngoại ô, hai trẻ đi khuất tầm nhìn):**
      > `Wide-angle dashcam perspective, suburban avenue in Vietnam during late afternoon shadows. A green city bus is pulled over at a crowded bus shelter. Two Vietnamese children emerge together from the blind spot behind the bus, about to cross the street while a scooter swerves to avoid them. High-contrast lighting between shaded sidewalk and bright road, authentic urban clutter, realistic color profile of a budget car dashcam.`

  - **Nhóm G2: Đêm mưa, người băng qua đường (Tầm nhìn hạn chế & Phản xạ ánh sáng)**
    - **G2.1 (`g2_01.png` — Đêm mưa lớn, người mặc áo mưa tối màu):**
      > `Nighttime dashcam photo taken through a wet car windshield during a heavy downpour on a Hanoi street. Windshield wipers are mid-sweep, leaving water streaks and raindrops on the glass. A pedestrian wearing a dark navy raincoat is jaywalking across the multi-lane road without a crosswalk. Intense blinding glare from oncoming car headlights and red taillights reflecting vividly off the soaked black asphalt. High ISO digital noise, low-light motion blur, authentic rainy night dashcam aesthetic.`
    - **G2.2 (`g2_02.png` — Đêm mưa phùn, người đẩy xe hàng rong):**
      > `Dashcam footage at night on a damp Vietnamese urban avenue during light drizzle. Colorful neon shop signs and yellow streetlights reflect on puddles across the street. A street vendor wearing a conical hat (nón lá) pushes a heavily loaded metal food cart slowly across the road, silhouetted and backlit by the car's headlights. Wet lens bokeh, slight motion blur, realistic low-light dashcam recording.`
    - **G2.3 (`g2_03.png` — Đêm mưa tại ngã tư đông xe máy):**
      > `POV dashcam view on a rainy night in Ho Chi Minh City approaching a busy intersection. Blurred streetlights and traffic signals through rain-speckled glass. A pedestrian holding a dark umbrella crosses hurriedly amidst dozens of commuters on motorbikes wearing colorful plastic rain ponchos. Heavy wet road reflections, headlight flare, grainy night-vision sensor artifacts, unpolished documentary style.`
    - **G2.4 (`g2_04.png` — Đêm khuya sau mưa, người mặc đồ đen sang đường bất ngờ):**
      > `Low-light dashcam capture at midnight on a poorly lit Vietnamese street right after rain. Dark wet pavement with sparse puddles. A person dressed completely in dark clothing steps suddenly into the road, abruptly illuminated by the harsh white beam of the car's headlights against a pitch-black background. Extreme contrast, blown-out highlights on the pedestrian, heavy digital sensor noise, wide-angle lens.`

  - **Nhóm G3: Ngõ hẹp ban ngày, nhiều người và xe đỗ (Không gian chật hẹp & Vật cản)**
    - **G3.1 (`g3_01.png` — Ngõ hẹp điển hình, ô tô đỗ lấn chiếm một bên):**
      > `Dashcam photo inside a very narrow Vietnamese alleyway (hẻm) during bright daytime. Two sedans are parked tightly along the left wall, reducing the path to a single narrow lane. Several local pedestrians are walking directly in the middle of the lane with their backs to the camera. Classic Vietnamese architecture with narrow tube houses, tangled overhead black power cables, small metal signs. Tight claustrophobic perspective, wide-angle lens distortion, natural colors.`
    - **G3.2 (`g3_02.png` — Ngõ khu dân cư buổi sáng, xe máy dựng kín hai bên):**
      > `Front dashcam footage moving slowly through a cramped residential alley in Hanoi in the morning light. Rows of motorbikes and scooters are parked densely on both sides of the narrow concrete path. Residents are walking, carrying groceries, and standing near doorways, leaving barely enough room for a car to pass. High visual clutter, dappled sunlight through overhanging balconies, authentic dashcam resolution.`
    - **G3.3 (`g3_03.png` — Hẻm nhỏ buổi trưa, xe tải nhỏ giao hàng chắn tầm nhìn):**
      > `Dashcam capture on a narrow Vietnamese side street under harsh midday sun. A small white box delivery truck is parked half on the narrow curb, blocking half the road and creating a blind spot. Pedestrians are squeezing past the parked truck right into the car's path. Strong high-contrast shadows, concrete utility poles covered in flyers, realistic street photography aesthetic.`
    - **G3.4 (`g3_04.png` — Ngõ chợ cóc ban ngày, người đi bộ và xe máy đan xen):**
      > `Dashcam frame in a bustling Vietnamese local street market alley during daytime. Shoppers walking on foot carrying plastic bags are mixed tightly with slow-moving scooters and bicycles. Parked cars, makeshift colorful market umbrellas, tarps, and plastic stools crowd the edges of the narrow road. Chaotic high-density environment, slight motion blur, raw unedited dashcam look.`

  - **Nhóm G4: Sương mù hoặc ngược sáng (Suy giảm độ tương phản cảm biến)**
    - **G4.1 (`g4_01.png` — Sương mù dày đặc buổi sáng sớm):**
      > `Dashcam photo on a Vietnamese suburban highway enveloped in thick, dense morning fog, visibility under 30 meters. A large passenger bus and two cars ahead appear as faint grey silhouettes with dimly glowing red taillights. A pedestrian in a jacket is walking dangerously close to the lane on the narrow asphalt shoulder. Muted desaturated colors, low contrast, misty atmosphere, realistic dashcam footage.`
    - **G4.2 (`g4_02.png` — Ngược sáng hoàng hôn chói mắt trực diện):**
      > `POV dashcam footage driving west on a Vietnamese road facing directly into a low, blinding setting sun. Intense golden-white lens flare and severe glare wash out the upper half of the frame. Dark underexposed silhouettes of cars ahead and a pedestrian crossing the road are barely visible against the bright road reflection. Blown-out highlights, crushed shadows, authentic dashcam exposure limitation.`
    - **G4.3 (`g4_03.png` — Ngược sáng bình minh kèm sương nhẹ):**
      > `Dashcam capture at early sunrise in Vietnam, bright morning sunbeams shining directly into the windshield camera lens. Hazy morning mist scatters the bright light, severely obscuring the view of several motorbikes and a person standing near the roadside curb. Chromatic aberration, lens flare streaks, realistic low dynamic range of an in-car camera.`
    - **G4.4 (`g4_04.png` — Sương mù vùng cao hoặc ngoại ô tầm nhìn dưới 20m):**
      > `Wide-angle dashcam view on a misty Vietnamese provincial road in heavy fog, visibility limited to 15 meters. Blurred yellow headlights of an oncoming vehicle pierce through the white mist. A person is standing near a parked cargo truck on the damp roadside shoulder. Wet asphalt, cold grey color palette, grainy low-contrast sensor output.`

  - **Nhóm G5: Giờ tan tầm đông đúc (Mật độ phương tiện hỗn hợp cực cao)**
    - **G5.1 (`g5_01.png` — Giờ tan tầm chiều tối, kẹt xe dày đặc):**
      > `Dashcam photo in the middle of a severely congested Vietnamese city street during evening rush hour. Bumper-to-bumper cars, a large green public bus, and hundreds of motorbikes and scooters weaving tightly between every small gap. Glowing red brake lights and headlights everywhere, urban chaos, tall buildings and Vietnamese billboards in the background. Wide-angle perspective, realistic dashcam colors.`
    - **G5.2 (`g5_02.png` — Giờ cao điểm buổi sáng tại ngã tư lớn):**
      > `Front dashcam footage at a crowded major intersection in Hanoi during morning rush hour. City buses, taxis, and a dense swarm of commuters on scooters wearing helmets and jackets. Several pedestrians are weaving carefully between stopped vehicles to cross the street. Overcast morning sky, exhaust haze, authentic urban traffic density, unedited dashcam frame.`
    - **G5.3 (`g5_03.png` — Tan tầm trước cổng khu công nghiệp/trường học):**
      > `Dashcam capture during chaotic rush hour outside a large Vietnamese factory gate in the late afternoon. Hundreds of workers in uniforms walking along the edge of the road, charter buses pulling over to pick up passengers, and dense motorbike traffic flowing past. Dust in the air, slight motion blur on moving vehicles, realistic dashcam frame.`
    - **G5.4 (`g5_04.png` — Chạng vạng giờ tan tầm đa làn xe):**
      > `POV dashcam view on a multi-lane Vietnamese urban boulevard at dusk rush hour, dense mix of sedans, city buses, motorbikes weaving closely, pedestrians near crosswalk, glowing headlights and taillights, authentic dashcam sensor quality.`

- **Số ảnh sinh ra:** 20 ảnh (sinh trực tiếp 4 ảnh cho mỗi nhóm trong 5 nhóm `G1..G5` theo bộ prompt trên)
- **Số ảnh giữ lại:** 20 ảnh (giữ nguyên toàn bộ `20/20` ảnh đạt yêu cầu góc nhìn dashcam từ trong cabin và đúng bối cảnh Việt Nam cho từng nhóm, không phải loại bỏ ảnh hỏng nặng).

- **Cấu trúc thư mục và quy ước đặt tên:**
  Toàn bộ 20 ảnh giữ lại được lưu trực tiếp trong `ai_images/` với định dạng PNG `1408×768 px`, đặt tên theo quy ước `<nhóm>_<số_thứ_tự>.png`:
  - `g1_01.png` – `g1_04.png`: Nhóm G1 (trẻ em bước ra trước/sau xe buýt & xe van đang đỗ).
  - `g2_01.png` – `g2_04.png`: Nhóm G2 (đêm mưa tại Hà Nội, người đi bộ/bán hàng rong qua đường).
  - `g3_01.png` – `g3_04.png`: Nhóm G3 (ngõ hẹp ban ngày nhiều xe đỗ, xe tải nhỏ, người đi bộ).
  - `g4_01.png` – `g4_04.png`: Nhóm G4 (sương mù dày trên quốc lộ và nắng ngược sáng chói).
  - `g5_01.png` – `g5_04.png`: Nhóm G5 (giờ tan tầm nội đô và cổng khu công nghiệp đông đúc).
  - `ai_images/boxes.xml`: Tệp nhãn chuẩn CVAT 1.1 (`Day17-ai-images`), tổng cộng **193 bounding box** hợp lệ (gồm `133 person`, `47 car`, `13 bus`), bỏ qua xe máy/xe đạp và các đối tượng nhỏ hơn `20×20 px`, có gắn cờ `occluded="1"` và `truncated="true"` đúng thực tế ảnh.

- **Lỗi thường gặp ở ảnh AI:**
  1. **Chữ trên biển hiệu và biển số xe bị biến dạng (text artifacts):** Các dòng chữ tiếng Việt trên biển quảng cáo ("Tạp hóa", "Hiệu thuốc", "Phở gia truyền"), bảng LED đầu xe buýt hoặc biển số xe ở xa đôi khi bị méo nét hoặc lặp cùng một mẫu chữ qua nhiều ảnh.
  2. **Watermark & HUD dashcam lặp lại:** Công cụ sinh ảnh để lại logo hình thoi nhỏ ở góc dưới bên phải và tự chèn dòng timestamp `REC / YYYY/MM/DD` ở góc ảnh (một số ảnh có thời gian không khớp ánh sáng thực tế ngoài trời).
  3. **Bất hợp lý vật lý nhẹ ở cảnh đông đúc (G5) và đêm mưa (G2):** Trong ảnh giờ tan tầm mật độ dày (`g5_02`, `g5_04`) có vài xe máy/người đi bộ ở tầm xa bị chồng hình nhẹ hoặc thiếu chi tiết bánh xe; một số ảnh mưa (`g2_02`) mặt đường ướt rất thật nhưng thiếu vệt mưa rơi tương tác trực tiếp với cần gạt nước.
  4. **Trùng lặp mẫu xe/biển hiệu giữa các ảnh:** Xe taxi xanh lá, biển "PHỞ GIA TRUYỀN / TẠP HÓA / SỬA XE" xuất hiện lặp lại khá thường xuyên giữa các nhóm khác nhau.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Điểm hơn của ảnh AI:**
    - **Tính chân thực thị giác & bối cảnh Việt Nam:** Ánh sáng tự nhiên (nắng gắt ngược sáng, chạng vạng, đèn đường Hà Nội phản chiếu trên nhựa đường ướt), kiến trúc nhà ống, dây điện, bảng hiệu tiếng Việt, xe buýt VinBus/HanoiBus, xe máy và áo mưa phản ánh chính xác domain Việt Nam mà CARLA Town03 kiểu Mỹ hoàn toàn không có.
    - **Đa dạng tình huống nguy hiểm (edge cases):** Dễ dàng bổ sung các ca còn thiếu ở lô CARLA như trẻ em chạy từ sau xe buýt/van, sương mù quốc lộ dày đặc, nắng chói ngược sáng, ngõ hẹp và giao thông hỗn hợp dày đặc giờ tan tầm.
    - **Cảm giác góc nhìn dashcam thật:** Có phần capo, bảng táp-lô, kính lái dính hạt nước và cần gạt mưa tự nhiên hơn camera gắn lơ lửng của mô phỏng.
  - **Điểm kém của ảnh AI:**
    - **Không có ground-truth tự động:** Phải tự kiểm tra và gán nhãn thủ công 193 bounding box vào `boxes.xml` (tốn công sức và dễ sai lệch biên hơn so với segmentation/box pixel-perfect xuất từ engine 3D của CARLA, đặc biệt không có instance mask hay chỉ số `visibility` chính xác).
    - **Khó kiểm soát nhất quán hình học & chuỗi thời gian:** Không xuất được chuỗi video liên tiếp theo vật lý chuẩn xác hoặc điều chỉnh từng tham số định lượng (FOV, pitch, khoảng cách chính xác `10–12 m`, số lượng xe/người) như CARLA; đôi khi sinh ra chữ lỗi, logo watermark hoặc chi tiết giải phẫu mờ ở vật thể xa.

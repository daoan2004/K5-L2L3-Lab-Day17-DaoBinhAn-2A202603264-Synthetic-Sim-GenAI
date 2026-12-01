# Ảnh sinh bằng AI

- **Model / công cụ:** công cụ sinh ảnh tích hợp `image_gen` trong Codex, sử dụng qua skill `imagegen`. Công cụ không trả về mã model/checkpoint cụ thể, nên không ghi là Stable Diffusion hay gán một tên model chưa xác minh. Không sử dụng CLI/API key riêng.
- **Ngày thực hiện:** 01/12/2026.
- **Số ảnh sinh ra:** 25. **Số ảnh giữ lại:** 25. **Số ảnh loại:** 0 sau khi rà trực quan; chưa thấy ảnh hỏng nặng đến mức phải loại. Vẫn còn lỗi chi tiết và sai khác so với prompt như ghi bên dưới.
- **Định dạng:** PNG, 1672×941 px, góc nhìn camera phía trước xe, khung ngang gần 16:9. Mỗi file là một cảnh riêng, không ghép nhiều cảnh thành một ảnh.
- **Cách sinh:** mỗi ảnh một yêu cầu riêng, không dùng ảnh CARLA làm ảnh tham chiếu. Prompt thay đổi bối cảnh, thời tiết, vị trí xe/người và mức che khuất; có yêu cầu hình học hợp lý, bánh xe chạm đường, không vẽ sẵn box/nhãn.

| Nhóm | Kịch bản | Số ảnh | Tên file |
|---|---|---:|---|
| G1 | Trẻ em xuất hiện từ sau xe buýt đang đỗ | 5 | `g1_01.png`–`g1_05.png` |
| G2 | Đêm mưa, người băng qua đường | 5 | `g2_01.png`–`g2_05.png` |
| G3 | Ngõ hẹp ban ngày, người và xe đỗ | 5 | `g3_01.png`–`g3_05.png` |
| G4 | Sương mù hoặc ngược sáng | 5 | `g4_01.png`–`g4_05.png` |
| G5 | Giờ tan tầm đông đúc | 5 | `g5_01.png`–`g5_05.png` |

## Nhận xét chất lượng và lỗi ảnh AI

- **G1:** thể hiện được trẻ em ló ra cạnh đầu xe buýt, có cả bus ở trái/phải và thay đổi màu xe. `g1_02.png` có người bị che nhiều; `g1_03.png` cho thấy trẻ đã bước ra rõ hơn và có người lớn bên xe. Tuy nhiên các ảnh vẫn thiên về cùng kiểu đường phố có cây và cửa hàng; mức che khuất không được điều khiển chính xác bằng tham số. Một số vị trí đặt xe hoặc hướng xe cần xem như cảnh tổng hợp, không mặc định là tổ chức giao thông hợp lệ ngoài đời.
- **G2:** mưa rơi, mặt đường ướt, đèn pha và phản chiếu rõ; áo mưa/ô tạo thêm ca che khuất. `g2_02.png` có hai người đi gần nhau, cần tách box; `g2_05.png` có ba người qua đường trong mưa. Kính lái có giọt nước và vùng lóa nên một số vật thể xa bị nhòe, không nên gán theo vật thể tưởng tượng trong phản chiếu.
- **G3:** có ngõ hẹp, nhà dân, dây điện, cây/chậu, xe con/van/xe tải nhỏ và người đi bộ. Không cố thêm bus vào ngõ quá hẹp. `g3_03.png` có người chỉ ló ra cạnh xe tải; `g3_05.png` có người dắt xe đạp, chỉ gán người theo lớp của đề. Một số xe đỗ khá sát tường hoặc chiếm nhiều lối đi; tỷ lệ không gian và chi tiết người xa vẫn cần xem xét.
- **G4:** `g4_01.png`, `g4_03.png`, `g4_04.png` thể hiện sương mù; `g4_02.png`, `g4_05.png` là ngược sáng. Vật thể xa mất tương phản, còn bóng người trong ngược sáng vẫn nhận dạng được. Ở `g4_05.png`, người không bị bus che rõ như prompt mong muốn; chân người gần mép kính lái và hiệu ứng ảnh mềm có thể làm việc xác định biên khó hơn. Giữ ảnh vì vẫn đạt nhóm ngược sáng, không báo cáo là đã kiểm soát đúng mức che khuất.
- **G5:** thể hiện nhiều ô tô, bus, xe máy và người, có che khuất tự nhiên giữa các phương tiện. `g5_03.png` có hàng xe máy trước camera; `g5_05.png` có đường ướt và giao thông đông. Số người/xe thực tế có thể khác con số yêu cầu trong prompt; một số người chỉ thấy đầu hoặc thân trên. Cần rà kỹ bàn tay, chân, gương xe và vật thể xa vì các chi tiết nhỏ có thể bị hòa lẫn hoặc không rõ.
- **Lỗi chung:** chữ tiếng Việt trên biển hiệu/bảng tuyến và biển số đôi khi sai ký tự, lặp mẫu hoặc không tự nhiên; không dùng các chi tiết này làm dữ liệu OCR. Các cảnh trông hợp lý ở mức tổng thể nhưng chưa được kiểm chứng vật lý như một môi trường mô phỏng. Ảnh có thể quá sạch/đẹp ở một số vùng, và nhiều cảnh cùng kiểu phố có cây, tạo thiên lệch phong cách. Việc rà ảnh ở đây không thay thế rà từng đối tượng khi gán nhãn.

## So với ảnh CARLA

- **Ảnh AI bổ sung tốt hơn:** bối cảnh Việt Nam với nhà phố, ngõ, cửa hàng, dây điện và xe hai bánh; nhiều kiểu người, trang phục và phương tiện; trẻ em ở vùng khuất cạnh bus; mưa, sương mù, ngược sáng và giờ tan tầm thể hiện đa dạng hơn. Mưa trong G2 dễ nhận ra hơn ở nhiều ảnh CARLA đã review.
- **Ảnh AI kém hơn:** không có nhãn mô phỏng tự sinh, instance mask, visibility chính xác hay thông số camera/khoảng cách/thời tiết có thể xác minh; không kiểm soát chính xác vị trí, số lượng và hình học đối tượng. Biển số, chữ và chi tiết giải phẫu có thể sai. Cần gán box thủ công và kiểm tra lại, không lấy nội dung prompt làm ground truth.
- **Vai trò trong bài:** bổ sung những tình huống còn thiếu của CARLA; chất lượng huấn luyện thực tế chưa được đo vì bài này chưa huấn luyện/đánh giá một mô hình nhận diện.

## Trạng thái gán nhãn

Đã gán nhãn đủ 25 ảnh và lưu [boxes.xml](../ai_images/boxes.xml) theo định dạng CVAT for images 1.1, task `Day17-ai-images`. Có **167 box: 104 `person`, 43 `car`, 20 `bus`**. Nhóm G3 là ngõ hẹp nên không có bus.

Box được chọn bằng quan sát ảnh thực tế, sau đó xuất XML bằng `simkit.cvat.write_xml`; không dùng nội dung prompt làm tọa độ hay nhãn tự động. Đã rà lại ảnh vẽ box, phóng vùng xa để phân biệt người với xe đỗ/chi tiết nền, tách người đi gần nhau và điều chỉnh các khung cắt mất đầu/chân. Tọa độ được quy đổi về ảnh gốc 1672×941 px.

Quy tắc áp dụng: box ôm phần nhìn thấy; người lái xe hai bánh thuộc `person`, van/xe tải thuộc `car`; không vẽ box riêng cho xe máy/xe đạp. Người nhìn rõ qua kính xe cũng được gán nếu đủ lớn. Bỏ qua vật có chiều rộng hoặc cao dưới khoảng 20 px và các hình quá mơ hồ để nhận dạng. Bật `occluded` khi thực sự bị vật khác che; đánh dấu `truncated` cho đối tượng chạm mép ảnh. Độ tối/nhòe đơn thuần không phải che khuất.

Đã kiểm tra đủ 25 tên ảnh/kích thước, lớp hợp lệ, box không rỗng và không vượt biên; XML đọc lại thành công bằng `simkit.cvat.parse_xml` và mở được qua `scripts/label_ai.py --resume ai_images/boxes.xml`. Các vật thể rất xa, bị mưa hoặc sương làm mờ vẫn có mức bất định khi gán nhãn bằng quan sát.

## Prompt thực tế đã dùng

Toàn bộ 25 prompt đầy đủ được lưu trong [generation_prompts.json](../ai_images/generation_prompts.json), đồng thời chép nguyên văn bên dưới để đối chiếu từng ảnh. Đây là mô tả yêu cầu gửi công cụ; kết quả có thể khác ở các chi tiết đã nêu.

### g1_01.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam dataset, G1 variant 1 of 5. Generate ONE landscape 16:9 photograph, a single continuous scene, no collage. View from a stopped car's forward dashcam at 1.6 metres above the road on a Vietnamese residential street in daylight. A parked public minibus on the right partially occludes a school-age child in ordinary casual clothing stepping out from behind its front end to cross the street; the child's head, torso and one leg are visible, the other leg is naturally occluded. One compact car farther ahead. Vietnamese townhouses, utility wires, roadside trees. Camera car safely stationary at a distance, no accident, no injuries. Natural documentary image, physically correct vehicle wheels touching road, plausible anatomy and perspective. Important subjects clear and larger than 20x20 pixels, moderate traffic. No drawn boxes, labels, watermark, timestamp or UI.
```

### g1_02.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G1. Overcast daylight, narrow residential street in central Vietnam with tiled roofs. Parked white city bus on the LEFT roadside facing the camera; a school-age girl with a backpack is emerging from behind its front corner, only head and upper body visible, lower body occluded by bus. A small white sedan ahead. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g1_03.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G1. Late afternoon on a Vietnamese suburban street, shops and low houses. A parked green bus on the RIGHT facing the camera. A school-age boy has just emerged beyond its front corner, his entire body now visible stepping toward road centre, accompanied by an adult still partly hidden. One car farther away. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g1_04.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G1. Morning on a Vietnamese residential lane with concrete houses, roadside plants and overhead wires. A yellow minibus parked on the LEFT facing camera. A school-age child in a red shirt is partly hidden at its front corner, visible head, torso and one leg. A silver hatchback in the middle distance. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g1_05.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G1. Cloudy late afternoon on a wider Vietnamese neighbourhood street after light rain. A parked blue public bus on the RIGHT facing camera; a school-age girl in a white shirt is just stepping out from behind its front corner, partly occluded. An adult pedestrian on the opposite sidewalk, a compact car ahead. Wet road, no collision. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g2_01.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G2. Night during heavy rain on a Hanoi street. One adult in a yellow raincoat crossing a zebra crossing, a blue city bus farther ahead and a white sedan to the left, visible rain streaks illuminated by streetlights, wet asphalt reflections. Pedestrian clearly visible in middle ground. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g2_02.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G2. Rainy night in a Vietnamese town, two adults crossing from the right, one holding a red umbrella that partly occludes their head. A parked bus at the left curb, dark sedan ahead, realistic puddles and headlight glare, visible falling rain. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g2_03.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G2. Heavy rainy night on a Vietnamese urban avenue. An older adult wearing a pale rain poncho crosses ahead of a stopped red car; a public bus in right middle distance. Strong wet-road reflections, readable person silhouette, moderate rain on windshield without hiding main subjects. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g2_04.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G2. Night monsoon shower on a Vietnamese residential road, adult in blue raincoat stepping out beside the front of a parked white bus on right. Child-free adult pedestrian scenario, silver car on opposite side. Rain streaks, warm street lamps, natural low contrast and some occlusion. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g2_05.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G2. Vietnamese city intersection at night in rain. Three adults in different clothing crossing on zebra stripes, one person partially occluded by another. Green bus stopped in left lane, two compact cars stopped behind crossing. Headlights reflected on wet asphalt, visible rain, realistic safe traffic. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g3_01.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G3. Daylight in a narrow Vietnamese alley with concrete townhouses, potted plants, overhead wires. One parked silver hatchback on right partially occludes an adult pedestrian emerging behind it, another adult walking along left wall. No bus because alley is too narrow; passable central lane. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g3_02.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G3. Bright cloudy morning in a narrow Hanoi alley, a parked white van on left, parked dark compact car farther right, two adults walking in the open centre and one person beside a doorway. Tile roofs, small storefronts, motorbikes parked at sides without obstructing pedestrians. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g3_03.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G3. Midday in a narrow Vietnamese neighbourhood alley, low tiled houses, a small blue delivery truck parked on right and a compact car on left farther away. An older pedestrian carrying a shopping bag walking toward camera, a second adult partly hidden by the truck. Realistic confined space. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g3_04.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G3. Afternoon in a Vietnamese urban alley with shop awnings, overhead electrical cables and uneven concrete road. Two parked compact cars spaced along left side, three pedestrians at different distances, closest adult in light shirt partly occluded by a car's front corner. No bus. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g3_05.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G3. Soft daylight on a small Vietnamese residential alley opening onto a wider street. A white van parked right, red hatchback left farther away, an adult pushing a bicycle and another adult walking near a doorway. Human bodies separate from bicycle, realistic anatomy, no bus. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g4_01.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G4. Early morning dense fog on a Vietnamese provincial road, viewed forward from car. Rear of a blue bus 15 metres ahead, white compact car to its left, an adult in reflective jacket walking on right shoulder. Depth-dependent fog, main subjects visible with softer distant background. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g4_02.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G4. Strong low sunset backlight on a Vietnamese city road, sun near horizon behind a bus in middle distance and two sedans. One adult crossing in the middle ground, dark silhouette with natural rim light but identifiable limbs. Restrained lens flare, avoid hiding subjects. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g4_03.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G4. Misty morning on a Vietnamese hillside town street with tiled-roof houses. A white minibus facing camera at right roadside, dark hatchback ahead, adult carrying a bag partially occluded by bus front corner. Moderate dense fog, diffuse cool daylight. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g4_04.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G4. Foggy dawn on a flat Vietnamese suburban road with roadside trees and townhouses. Green public bus seen from rear in left lane, silver van in right lane, two adults on right shoulder, one partly behind the van. Clear near foreground with increasing fog depth. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g4_05.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G4. Late afternoon strong backlight after rain on a Vietnamese neighbourhood avenue. Parked blue bus to right, a compact car driving away ahead, adult in light shirt crossing from beside bus, partially hidden lower body. Wet asphalt with low sun reflections, controlled glare, identifiable objects. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g5_01.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G5. Vietnamese urban rush hour at dusk. Forward dashcam at a red light, a blue city bus in left lane, three cars staggered ahead, five helmeted scooter riders between lanes, two pedestrians crossing in foreground. Realistic spacing, several partial occlusions, all vehicles grounded. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g5_02.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G5. Busy Vietnamese city street during afternoon rush hour near a market. White bus on right, two compact cars and one small van ahead, four helmeted motorcyclists, three pedestrians near road edge. Vietnamese shophouses and market awnings, realistic diverse clothes and plausible anatomy. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g5_03.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G5. Hanoi rush hour in cloudy daylight at a busy intersection. Green city bus ahead slightly left, red sedan and silver taxi in right lane, six helmeted motorcyclists stopped in queues, two adults crossing zebra stripes. Distinct people even when partially occluded, natural street photograph. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g5_04.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G5. Ho Chi Minh City evening rush hour with warm streetlights. A public bus stopped to left, white sedan and dark van ahead, four scooter riders, an adult with shopping bags crossing and another adult on sidewalk. Dense but physically coherent traffic, no accident, no crowd blending. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

### g5_05.png

```text
Use case: photorealistic-natural. Asset type: synthetic dashcam object-detection dataset. Generate ONE landscape 16:9 documentary photograph, single scene, no panels or collage. Forward-facing camera mounted inside a safely stationary car, eye height 1.6m, realistic wide-angle street perspective, subtle lower windshield edge. G5. Vietnamese city rush hour after rain in late afternoon. A red-and-white public bus in right middle distance, three cars in staggered lanes, five helmeted scooter riders, three pedestrians crossing at a signal. Wet asphalt, shopfronts, partial vehicle occlusions, enough separation for visible-part boxes. Natural plausible anatomy and vehicle geometry, wheels touching road, no accident or injury. Vietnamese street context. Main people and vehicles clearly identifiable and larger than 20x20 pixels. No annotation boxes, labels, watermark, timestamp or UI.
```

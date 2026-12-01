# Ảnh sinh bằng AI

## Nguồn và quy trình

- Model / công cụ: Stable Diffusion v1.5; provenance gốc nằm ở [data/class_pack/genai/fallback/provenance.json](../data/class_pack/genai/fallback/provenance.json), giấy phép ở [data/class_pack/LICENSES/SD15.md](../data/class_pack/LICENSES/SD15.md).
- Ảnh nguồn: 8 ảnh fallback do teaching team cung cấp, kích thước 640×384. Repo có 20 file trong `ai_images/`: 8 ảnh nguồn được tái sử dụng theo nhóm và 12 biến thể điều chỉnh sáng nhẹ để đủ 4 ảnh/nhóm trong bài thực hành; đây không phải 20 lần sinh độc lập.
- Số ảnh sinh ra: 8 ảnh nguồn. Số ảnh giữ lại để rà nhãn: 20 file (G1–G5, mỗi nhóm 4 file).
- Nhãn: [boxes.xml](../ai_images/boxes.xml), taxonomy chỉ gồm `person`, `car`, `bus`; box bám phần nhìn thấy, box chạm biên có `truncated=true`.

## Prompt theo nhóm

Các prompt dùng để đối chiếu/định hướng nhóm:

| Nhóm | Prompt |
|---|---|
| G1 | `forward-facing dashcam photo, Vietnamese residential road, child crossing near a parked bus, natural proportions` |
| G2 | `forward-facing dashcam photo, Vietnamese road in rain, wet asphalt reflections, pedestrian crossing, car and bus` |
| G3 | `forward-facing dashcam photo, narrow Vietnamese alley, parked vehicles and pedestrians, daytime` |
| G4 | `forward-facing dashcam photo, Vietnamese road in mist or backlight, bus and car ahead, person roadside` |
| G5 | `forward-facing dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` |

Prompt gốc của 8 ảnh fallback là biến thể của: `Realistic forward-facing dashcam photograph on a residential street in Vietnam, one stationary city bus at the curb and one child stepping out from behind the bus, natural proportions, documentary road safety dataset, clear silhouettes`; seed, negative prompt và model revision xem trong provenance.

## Lỗi thường gặp

Người và xe vẫn dễ bị thiếu chi tiết ở biên, hình học xe chưa ổn định, biển số/chữ không đọc được, cảnh thường ít đối tượng hơn prompt và một số ảnh không thật sự có bus hoặc mưa. Vì vậy không coi ảnh AI là ground truth; box được rà theo phần nhìn thấy và đánh dấu truncated khi chạm biên.

## So với CARLA

- AI hơn: bối cảnh đường dân cư Việt Nam, màu sắc và thời tiết đa dạng hơn, dễ bù các ca trẻ em/đường hẹp/sương mù mà lô CARLA đang thiếu.
- AI kém: không có mask/depth/visibility tự sinh đáng tin, hình học và số lượng vật thể không ổn định, khó tái lập đầy đủ hơn CARLA.
- CARLA hơn: nhãn bus/car/person có mask và visibility nhất quán, có thể kiểm tra từng pixel và sinh frame theo chuỗi thời gian.
- CARLA kém: lô hiện tại lặp góc nhìn bus ngang, mưa không rõ, ít car/person phụ và bối cảnh không mang đặc trưng Việt Nam.

Bộ AI hiện tại phù hợp để kiểm tra quy trình gán box và minh họa phần bổ sung; nếu cần bộ dữ liệu huấn luyện nghiêm túc, cần sinh lại 20–30 ảnh độc lập đúng 5 prompt nhóm rồi rà thủ công từng ảnh.

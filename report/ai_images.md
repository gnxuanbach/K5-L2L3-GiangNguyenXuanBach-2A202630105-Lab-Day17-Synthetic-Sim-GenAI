# Ảnh sinh bằng AI

- **Model / công cụ:** `stable-diffusion-v1-5/stable-diffusion-v1-5` trên Google Colab (sinh lô 25 ảnh ban đầu) kết hợp Antigravity sinh bổ sung 8 ảnh góc nhìn dashcam để thay thế các ảnh hỏng nặng.
- **Prompt (ghi các prompt đã dùng):**
  - `g1`: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - `g2`: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - `g3`: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - `g4`: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - `g5`: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- **Số ảnh sinh ra:** 25 ảnh (Stable Diffusion v1.5) + 8 ảnh bổ sung = 33 ảnh. **Số ảnh giữ lại:** **20 ảnh** (đủ 5 nhóm G1–G5, mỗi nhóm 4 ảnh, kích thước `768×432`, gồm 12 ảnh chọn lọc từ SD v1.5 và 8 ảnh bổ sung.
- **Lỗi thường gặp ở ảnh AI:**
  1. **Trôi góc nhìn camera:** Với cảnh đông đúc (`g5`), SD v1.5 thường sinh góc nhìn từ trên cao kiểu CCTV/cầu vượt thay vì góc dashcam từ trong kính lái ô tô.
  2. **Nhòe và biến dạng vật thể:** Cảnh đêm mưa (`g2`) dễ bị nhòe chuyển động kéo vệt sáng làm biến dạng ô tô/người; người đi xe máy trong ngõ hẹp hoặc giờ tan tầm dễ bị dính liền hoặc méo chi tiết tay chân.
  3. **Bỏ sót đối tượng theo prompt:** Ở cảnh sương mù dày (`g4`), mô hình hay bỏ sót `bus` hoặc `car`, chỉ sinh đường trống với một người đứng ven đường (đã loại `g4_03`, `g4_04` gốc và bổ sung ảnh mới).
  4. **Chữ và biển số giả:** Biển hiệu cửa hàng, bảng tuyến xe buýt và biển số xe bị méo chữ hoặc lặp lại dãy số mẫu.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn:** Tái hiện sát bối cảnh đường phố Việt Nam như ngõ hẹp, nhà ống, dây điện chằng chịt, mật độ xe máy cao, thể hiện rõ hiệu ứng mưa đêm phản chiếu mặt đường, sương mù dày và các ca hiếm như trẻ em bất ngờ bước ra từ sau xe buýt mà lô CARLA S-01 còn thiếu.
  - **Ảnh AI kém:** Không có nhãn ground-truth tự động phải tự rà và vẽ box thủ công trong `boxes.xml`, không có instance/class mask hay chỉ số visibility chính xác; khó kiểm soát chặt góc camera, khoảng cách và số lượng vật thể theo tham số kỹ thuật; hình học xe và người dễ bị biến dạng nhẹ.

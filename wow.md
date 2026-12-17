# Ý tưởng “Wow” — Mây Coffee (Sông Hương, Huế)

Để 10 giây quay màn hình đủ sức khiến người xem dừng lại, toàn bộ trải nghiệm được dựng từ **hai cảnh WebGL GLSL thời gian thực**, **viên đá pha lê hữu cơ nổi động** và **không gian âm thanh chill sông Hương** sinh trực tiếp bằng code (không cần cài đặt hay thư viện ngoài):

1. **Sông Hương & Cầu Trường Tiền thời gian thực (Fixed WebGL Shader)**
   - Toàn trang trôi trên mặt nước sông Hương sống động dựng bằng **fBM noise + silhouette 6 nhịp cầu Trường Tiền** có lan can giàn thép mảnh phản chiếu theo sóng nước.
   - **Cuộn trang kể chuyện 4 hồi**: bầu trời, mây và mặt nước chuyển sắc liên tục qua **Hồi I (Sương mai Trường Tiền) → Hồi II (Rót 4 tầng cà phê muối) → Hồi III (Hoàng hôn mật ong) → Hồi IV (Đêm đèn sông Hương)**.
   - Chạm/nhấn vào bất kỳ vùng trống nào để thả **vòng gợn sóng ánh sáng** lan ra trên sông Hương.

2. **Tương tác chữ ký: Khuấy kem muối & Đá pha lê sống động (Fluid Shader + Sculpted Ice)**
   - Bên trong ly thủy tinh ở mục **4 tầng vị**, chất lỏng chạy **shader dòng xoáy fBM domain-warping** mô phỏng sữa đặc, cà phê phin rang mộc, caramel và kem muối biển.
   - **4 viên đá SVG tạo khối hữu cơ**: mỗi viên có hình dáng cắt tay riêng, độ trong khúc xạ 2 lớp (ánh sáng lạnh ở trên, nhuộm màu hổ phách cà phê ở đáy), vết nứt và bọt khí bên trong. Đá **trôi nổi độc lập theo nhịp sóng** và **xô nghiêng va nhẹ** khi bạn bấm khuấy ly.

3. **Âm thanh chill sông Hương (Web Audio API)**
   - Mặc định tắt để lịch sự với người xem. Khi bật nút **Chill sông**, trình duyệt tổng hợp trực tiếp:
     - **Gió sông Hương** (pink noise lọc thông thấp dao động chậm theo LFO).
     - **Hợp âm lo-fi ấm** (`Fmaj7 → Em7 → Dm9 → Cmaj9`) lan nhẹ mỗi 7 giây.
     - **Chuông gốm ngũ cung** rơi ngẫu nhiên trong trẻo.
     - **Tiếng chạm đá (ice clink)** tinh tế mỗi khi bạn nhấn **Khuấy nhẹ ly cà phê**.

4. **Tối ưu hiệu năng & tôn trọng người dùng**
   - Tự giảm độ phân giải render (`dpr`) trên điện thoại, gỡ bỏ ảnh hero ẩn thừa để nhẹ bộ nhớ, hỗ trợ `prefers-reduced-motion` và giữ nguyên toàn bộ nội dung quán (tên món, giá, giờ mở cửa, nút `VI / EN`, `Sáng / Chiều / Đêm`, bưu thiếp Huế và vé đặt góc hiên sông).

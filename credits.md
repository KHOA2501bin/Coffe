# Nguồn hình ảnh, đồ họa & âm thanh — Mây Coffee

Toàn bộ hình ảnh, shader WebGL và âm thanh trên landing page **Mây Coffee (Huế)** đều được **tự tạo riêng cho dự án**, không sử dụng tài nguyên bản quyền bên thứ ba.

## 1. Hình ảnh (Tự tạo bằng Google Imagen, nhúng trực tiếp Base64 vào `index.html`)

| Tệp nội bộ | Tỷ lệ | Mô tả sử dụng | Nguồn |
| --- | --- | --- | --- |
| `hero.jpg` | 16:9 | Hiên gỗ nhìn ra sông Hương và cầu Trường Tiền mờ sương cùng ly cà phê muối và phin đồng. | Google Imagen (tự tạo trong dự án) |
| `salt_coffee.jpg` | 3:4 | Cận cảnh ly thủy tinh khía cà phê muối nhiều tầng với kem mặn mịn và muối hoa tuyết. | Google Imagen (tự tạo trong dự án) |
| `balcony.jpg` | 3:4 | Góc cửa chớp gỗ xanh cũ, bàn gỗ thấp, ghế mây hướng sông Hương. | Google Imagen (tự tạo trong dự án) |
| `pouring.jpg` | 3:2 | Khoảnh khắc rót lớp kem muối béo mịn từ bình gốm vào ly cà phê đá. | Google Imagen (tự tạo trong dự án) |
| `lotus_tea.jpg` | 4:3 | Trà sen Huế đá thanh mát điểm cánh sen hồng và lát tắc mỏng. | Google Imagen (tự tạo trong dự án) |
| `pastry_hue.jpg` | 4:3 | Bánh sừng bò caramel muối và bánh tart kem nhỏ trên đĩa gốm thủ công. | Google Imagen (tự tạo trong dự án) |

## 2. Đồ họa thời gian thực & Âm thanh (100% viết bằng code nội tuyến)

- **WebGL Perfume River & Trường Tiền Bridge Shader (`#riverWebGL`)**: Shader GLSL tự viết (fBM procedural clouds, silhouette 6 nhịp cầu Trường Tiền phản chiếu, chuyển sắc 4 hồi theo vị trí cuộn, gợn sóng khi chạm/nhấn). Không dùng thư viện ngoài hay video quay sẵn.
- **WebGL Fluid Coffee & Salt-Cream Shader (`#coffeeShaderCanvas`)**: Shader GLSL fBM domain-warping tự viết, phản ứng khi kéo/chạm trực tiếp lên ly để khuấy kem muối vào cà phê.
- **Âm thanh gió sông tùy chọn**: Sinh trực tiếp bằng **Web Audio API** (pink noise lọc thông thấp). Mặc định tắt, không tải tệp âm thanh bên ngoài.

## 3. Phông chữ

- **Cormorant Garamond** — Thiết kế bởi Christian Thalmann (Catharsis Fonts), [Google Fonts](https://fonts.google.com/specimen/Cormorant+Garamond), giấy phép **SIL Open Font License 1.1 (OFL)**.
- **Be Vietnam Pro** — Thiết kế bởi Lâm Bảo, Tony Lê & Việt Anh Nguyễn, [Google Fonts](https://fonts.google.com/specimen/Be+Vietnam+Pro), giấy phép **SIL Open Font License 1.1 (OFL)**. Tối ưu đầy đủ dấu tiếng Việt.

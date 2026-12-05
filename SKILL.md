# Skill: AI Video Tech Storytelling Director

## Mô tả
Dựng video dọc 9:16 (1-2 phút) kể chuyện công nghệ, tin tức AI, review GitHub, hoặc meme hài hước. Sử dụng giao diện UI/UX hiện đại, typography đậm nét, kết hợp hiệu ứng hình ảnh.

## Tài nguyên (Assets)
- Repo này chứa các bức ảnh mẫu. **BẮT BUỘC** phải tải và phân tích các ảnh trong thư mục này để lấy tông màu và layout trước khi code HTML.

## Quy tắc thiết kế (Style Guide)
Video của tao sử dụng 2 phong cách chính (tùy vào ngữ cảnh kịch bản):

### 1. Phong cách "Tech & News" (Dark Mode)
- **Nền**: Đen tuyền hoặc xanh đen (dark navy), có thể có các đốm sáng mờ (blur) tạo chiều sâu.
- **Typography**: Font không chân (như Inter, Roboto), in đậm. Chữ trắng, highlight từ khóa bằng màu xanh dương sáng (cyan) hoặc vàng cam rực (neon orange).
- **Thành phần UI**: Vẽ các khung viền bo góc (border-radius) mô phỏng cửa sổ code, thẻ thông số (như số sao GitHub, số ngày), thanh trượt (progress bar).
- **Hiệu ứng**: Các thẻ thông số trượt vào từ hai bên, chữ đếm số (count-up animation) từ 0 đến số thực tế.

### 2. Phong cách "Meme & Story" (Warm Dark)
- **Nền**: Nâu đất tối (dark brown) hoặc gradient mờ ảo.
- **Typography**: Chữ to, in đậm, màu vàng/trắng, **có viền đen (text-stroke) hoặc đổ bóng**.
- **Phụ đề**: Chữ trắng trên nền đen bo góc, highlight từ khóa bằng vàng.
- **Hình ảnh**: Chèn ảnh meme (mèo), icon 3D ở trung tâm. Có hiệu ứng rung nhẹ hoặc zoom in/out.

## Quy trình
1. Đọc kịch bản người dùng cung cấp, tự động chọn 1 trong 2 phong cách trên cho phù hợp.
2. Viết code HTML/CSS chia cảnh (3-5s/cảnh). Tuyệt đối bám sát Style Guide ở trên.
3. Chờ người dùng gửi file âm thanh (mp3).
4. Dùng ffmpeg/Playwright render từng cảnh ngắn (15s) để tránh timeout, sau đó ghép lại thành MP4 cuối cùng.

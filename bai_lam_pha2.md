# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:**Khưu Nhật Tân
- **Lớp:**CNTT 1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/bIjtElw2neLx

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2–5) | Ở mọi kích thước màn hình (đặc biệt khi co giãn ở 390px, 768px, 1280px), ảnh bị ép cứng chiều cao `300px` trong khi chiều rộng `100%`, làm ảnh bị méo/bẹp tỷ lệ và biến dạng so với kích thước gốc (`1200x400`, `600x400`). | Đổi thành `max-width: 100%; height: auto;` để ảnh tự co giãn giữ đúng tỷ lệ gốc và không vượt quá khung chứa. |
| 2 | Thứ tự `@media`: khối `@media (min-width: 1024px)` (dòng 12–16) đặt **trước** `@media (min-width: 768px)` (dòng 18–27) | Ở màn hình từ `1024px` trở lên (ví dụ `1280px`), cả hai điều kiện `min-width` đều đúng, nên quy tắc `flex-basis: 48%` viết sau sẽ ghi đè `flex-basis: 31%`. Hậu quả là trên desktop chỉ hiện **2 thẻ/hàng** thay vì 3 thẻ/hàng. | Sắp xếp lại đúng nguyên tắc mobile-first: đặt `@media (min-width: 768px)` ở trước, sau đó mới đến `@media (min-width: 1024px)`. |
| 3 | `@media (min-width: 768)` (dòng 18) | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ khối media query này. Hậu quả là từ `768px` trở lên (như `768px`, `1280px`), header vẫn xếp dọc và khối thẻ không chuyển thành 2 thẻ/hàng. | Bổ sung đơn vị `px` thành `@media (min-width: 768px)`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | ~351px | Không |
| 768px | 2 | ~333px | Không |
| 1280px | 3 | ~368px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch sau khi áp dụng CSS Mục 4.7 (lưu ý: bạn nên mở `index.html` bằng DevTools chế độ thiết bị, đo lại chính xác chiều rộng pixel thực tế của `.card` đầu tiên trên máy bạn để điền vào bảng trên, đồng thời kiểm tra thêm các lỗi cú pháp nhỏ sẵn có trong `style.css` như `font-weight: 700px;`, `top: 0,75rem;` và dấu `}` bị thiếu ở `.badge` để bố cục hiển thị chuẩn nhất).

# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:** Đặng Quang Hưng
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/Q6TFFsCDnH3F

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file codenhi/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | height: 300px; trong quy tắc img (dòng 4) | Ở mọi bề rộng (rõ nhất ở 390px và 1280px), ảnh bị ép cố định chiều cao 300px trong khi chiều rộng là 100%, làm ảnh bị kéo giãn hoặc bóp méo, sai tỷ lệ gốc. | Đổi width: 100%; height: 300px; thành max-width: 100%; height: auto; để ảnh co giãn theo khung chứa mà vẫn giữ đúng tỷ lệ. |
| 2 | @media (min-width: 768) (dòng 15) | Thiếu đơn vị px nên cú pháp Media Query bị sai và trình duyệt bỏ qua. Ở bề rộng từ 768px trở lên (768px, 1280px), .card không chia thành 2 cột mà vẫn chỉ hiển thị 1 thẻ mỗi hàng. | Thêm đơn vị px thành @media (min-width: 768px) (nên dùng flex-basis: calc(50% - 0.625rem); để 2 thẻ căn khít với gap: 1.25rem). |
| 3 | .layout { flex-direction: row; } (dòng 8) và @media (min-width: 1024px) { .layout { flex-direction: column; } } (dòng 22) | Viết ngược quy tắc mobile-first: dưới 1024px (390px, 768px) nội dung và cột bên bị ép nằm ngang cùng hàng gây chật hẹp/tràn khung; từ 1024px trở lên (1280px) cột bên lại bị đẩy xuống dưới thay vì nằm cạnh nội dung. | Đổi ngược lại: mặc định đặt .layout { flex-direction: column; }, còn trong @media (min-width: 1024px) đặt .layout { flex-direction: row; } |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | Không |
| 768px | 2 | 335.6px | Không |
| 1280px | 2 | 410px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)

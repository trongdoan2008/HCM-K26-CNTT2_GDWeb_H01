# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:**Đoàn Hữu Trọng
- **Lớp:**CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**claue
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://claude.ai/share/fa45d0a4-a300-45fc-8c18-a59d3e6b5c5a

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tranggiay/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 5 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)
| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Mọi bề rộng: ảnh luôn cao 300px nên bị méo, mất tỉ lệ. Rõ nhất ở 390px, banner 3:1 bị bóp gần thành hình vuông. | `img { max-width: 100%; height: auto; }` |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị `px` nên cả khối bị bỏ qua. Từ 768px đến 1023px vẫn 2 thẻ mỗi hàng; từ 768px trở lên header vẫn xếp dọc. | `@media (min-width: 768px)` |
| 3 | `.card { flex-basis: 20%; }` (trong khối 1024px) | Từ 1024px: 5 thẻ × 20% cộng thêm `gap` vượt quá 100%, nên hàng đầu chỉ có 4 thẻ, thẻ thứ 5 rớt xuống dòng. | `flex-basis: 18%;` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 390 | không |
| 768px | 1 | 768 | không |
| 1280px | 1 | 1280| không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

số thẻ mỗi hàng là 1 ở cả bề rộng trong khi yêu cầu là 2 3 và 5 nguyên nhân là .card-list chx có display-flex và flex-wrap: wrap đang là display-block nên flex-basis của .card không có tác dụng
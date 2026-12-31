# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:** Phạm Vũ Tuấn Kiệt
- **Lớp:** CNTT2
- **Link repository:** https://github.com/slendynew34/CNTT2_GDWeb_H01/blob/main/bai_lam_pha2.md
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b35c47b-4ea8-83ec-846d-888a4a91ca9f

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |```width: 100%; height: 300px;```|Ở mọi bề rộng, ảnh có thể bị méo do chiều cao cố định.|Đổi thành ```max-width: 100%; height: auto;```|
| 2 |```.hero {flex-direction: row;}```|Ở mọi bề rộng, flex-direction không hoạt động, chữ và ảnh không xếp theo bố cục Flexbox.|Thêm `display: flex;` vào `.hero`.|
| 3 |```@media (min-width: 1024px) {.card {flex-basis: 33.33%;}}``` ```@media (min-width: 768px) {.hero {flex-direction: row;}.hero-img {width: 45%;}.card {flex-basis: 48%;}}```|Từ 1024px trở lên, quy tắc 768px được viết sau ghi đè flex-basis: 33.33% thành 48%, khiến chỉ còn 2 thẻ thay vì 3 thẻ mỗi hàng.|Đưa truy vấn 768px lên trước, 1024px xuống sau.|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)

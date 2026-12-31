# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:** Vũ Quốc Linh
- **Lớp:** CNTT1
- **Link repository:** https://github.com/qwlinh/HN-K26-CNTT1-GDWeb_H01/tree/main
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b360991-18dc-83ec-89b7-adc629855092

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | height: 300px | làm ảnh bị méo, không giữ tỉ lệ. | Đổi thành height: auto. |
| 2 | flex-basis: 25% | không đúng yêu cầu 23% ở màn hình 1024px trở lên. | Đổi thành 23%. |
| 3 | @media (min-width: 1024px) đặt trước @media (min-width: 768px). | Ở màn hình từ 1024px, quy tắc 768px viết phía sau ghi đè flex-basis: 25%, khiến thẻ chỉ còn 31%. | Đặt media query 768px trước 1024px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 2 | 172px | Không |
| 768px | 3 | 228px | Không |
| 1280px | 4 | 269px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Kết quả kiểm tra ở cả 3 kích thước đều đúng yêu cầu. Trang không bị cuộn ngang, các thẻ và header hiển thị đúng bố cục responsive.

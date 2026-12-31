# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:** Trần Đức Tài
- **Lớp:** HNKS26CNTT3
- **Link repository: https://github.com/TranDucTaiCNTT3/HNKS26CNTT3_GDWeb_H01.git**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): Gemini**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px
- [ ] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
| :--- | :--- | :--- | :--- |
| 1 | img { width: 100%; height: 300px; } | Mọi bề rộng: ảnh bị méo, mất tỉ lệ gốc do ép cứng chiều cao 300px. | Đổi thành max-width: 100%; height: auto; |
| 2 | Đặt @media (min-width: 1024px) trước @media (min-width: 768) | Ở 1024px: flex-basis: 48% ghi đè 23%, làm desktop chỉ còn 2 thẻ/hàng thay vì 4. | Đảo @media (min-width: 768px) lên trước 1024px. |
| 3 | @media (min-width: 768) | Thiếu px nên trình duyệt bỏ qua. Ở  768px, giao diện vẫn xếp dọc như điện thoại. | Thêm đơn vị px: @media (min-width: 768px) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
| :--- | :--- | :--- | :--- |
| 390px | 1 | 358.8px | Không |
| 768px | 2 | 339.1px | Không |
| 1280px | 4 | 276px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo hoàn toàn khớp với yêu cầu Mục 4.7 

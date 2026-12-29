# Nhật ký giữ - sửa - loại bỏ: trang Mũ Xinh Đi Học

Họ tên: Nguyễn Duy Minh Hà
Lớp: CNTT1

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc đang thắng trong ngăn Styles (kể cả khối `@media` nào), chiều cao hay bề rộng đo bằng DevTools ở một bề rộng cụ thể (320, 390, 768, 1024, 1280 px), số thẻ mỗi dòng.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `.product-grid { display: flex; flex-wrap: wrap; gap: 16px; }` (`css/style.css`) | Giữ | Lưới là hộp linh hoạt có xuống dòng, khoảng cách đặt ở hộp cha như yêu cầu | Chế độ thiết bị: 390 px một thẻ mỗi dòng; 1280 px ba thẻ mỗi dòng; khoảng cách giữa hai thẻ đo được 16 px |
| `img { max-width: 100%; height: auto; }` (`css/style.css`, dòng 22-25) | Giữ | Ảnh co theo hộp chứa và giữ tỷ lệ 480:360 | Script mục `anh_co_gian_s11()` đạt; sáu thẻ img ở `index.html` đều có `width="480"` và `height="360"` |
| `.main-nav { display: block; }` (`css/style.css`, dòng 50-52) | Sửa | Yêu cầu menu bốn liên kết luôn hiện ở mọi bề rộng | Trước sửa quy tắc `display: none` tại dòng 36 làm menu mất ở 390 px; đã đổi thành `display: block` để menu luôn hiện |
| Nút `Menu` trong `index.html` (đã loại) và `.menu-button` trong `css/style.css` (đã loại) | Loại | Yêu cầu điện thoại chỉ cần logo, menu luôn hiện và giỏ hàng; nút Menu không có chức năng bật/tắt khi không dùng JavaScript | Sau sửa, trang không còn nút Menu; script mục `khong_dung_s05()` và mục kiểm cấu trúc vẫn đạt |
| `.filter-panel { display: none; }` (`css/style.css`, dòng 89-95); `@media (min-width: 768px)` (`css/style.css`, dòng 176) | Giữ | Khung lọc phải ẩn ở 390 và 768 px, chỉ hiện từ 1024 px | Quy tắc gốc là `display: none`; đã loại quy tắc mở khung lọc trong khối 768 px; khung lọc có `display: block` riêng tại dòng 210 trong khối 1024 px |
| `.add-link { padding: 12px 12px; }` (`css/style.css`, dòng 128-140) | Sửa | Nút Thêm vào giỏ phải là vùng chạm cao ít nhất 44 px và chỉ dùng thuộc tính đã học | Trước sửa padding 4 px hai chiều cho chiều cao khoảng 30 px; sau sửa padding 12 px hai chiều cộng chiều cao dòng khoảng 22 px, tổng khoảng 46 px |
| `.cart-link { display: block; padding: 10px 16px; }` (`css/style.css`, dòng 73-82); `.main-nav a { display: block; padding: 10px 12px; }` (`css/style.css`, dòng 63-71) | Giữ | Liên kết Giỏ hàng và menu có vùng chạm cao ít nhất 44 px theo thiết kế | Padding dọc 10 px cộng chiều cao dòng khoảng 26 px theo `line-height: 1.6` nên hai loại liên kết đều đạt khoảng 46 px |
| `.filter-panel { display: block; flex: 0 0 220px; }` (`css/style.css`, dòng 209-212) | Sửa | Khung lọc phải hiện, rộng 220 px và không co giãn từ 1024 px | DevTools 1024 px và 1280 px đo được `filter: block`, `filterWidth: 220px`; trước sửa vẫn `display: none` dù đã vào khối 1024 px |
| Quy tắc màu trong `css/style.css` và `body` | Giữ | Tất cả cặp chữ/nền chính đạt mức tương phản tối thiểu 4,5 : 1 | Tỷ lệ tính được: thân bài 14,88; tiêu đề/logo/menu 6,03; menu trên nền xanh nhạt 5,63; giỏ hàng 9,38; giá 6,62; nút Thêm 6,38; chân trang 13,09 |
| Quy tắc responsive 320–1400 px (`css/style.css`) | Giữ | Trang không tạo thanh cuộn ngang và giữ đủ số thẻ theo từng ngưỡng | DevTools quét từng px 320–1400: 0 px có `scrollWidth > innerWidth`; 320/390 px 1 thẻ/dòng; 768 px 2 thẻ/dòng; 1024/1280/1400 px 3 thẻ/dòng |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, đo kích thước, chế độ thiết bị) | So với yêu cầu ở từng bề rộng |
|---|---|---|---|---|
| Menu bị ẩn ở điện thoại (`css/style.css`, dòng 50-52) | Không phát hiện; script không kiểm nội dung hiển thị | Không xác nhận được trực tiếp do W3C bị Cloudflare chặn | Styles trước sửa có quy tắc `display: none`; đã đổi thành `display: block` | 390 px sai trước sửa; đã sửa theo quy tắc gốc |
| Nút Menu thừa và không hoạt động (`index.html`, dòng đã loại; `css/style.css`) | Không phát hiện; script chỉ kiểm không dùng JavaScript | Không xác nhận được trực tiếp do W3C bị Cloudflare chặn | Bố cục không cần nút Menu vì bốn liên kết phải luôn hiện | Sai theo yêu cầu mọi bề rộng; đã loại |
| Khung lọc hiện sớm ở 768 px (`css/style.css`, khối 768 px) | Không phát hiện; script không kiểm hiển thị theo yêu cầu | Không xác nhận được trực tiếp do W3C bị Cloudflare chặn | Styles trước sửa có `.filter-panel { display: block }` trong khối 768 px | Sai tại 768 px; đã loại quy tắc |
| Khung lọc không hiện ở 1024 px (`css/style.css`, dòng 209-212) | Không phát hiện; script không đo trạng thái hiển thị | Không xác nhận được trực tiếp do W3C bị Cloudflare chặn | Styles tại 1024 px trước sửa vẫn `display: none`; đã thêm `display: block` | 1024/1280 px sai trước sửa; đã sửa |
| Nút Thêm vào giỏ thấp hơn 44 px (`css/style.css`, dòng 128-140) | Không phát hiện; script không đo chiều cao thực | Không xác nhận được trực tiếp do W3C bị Cloudflare chặn | Trước sửa padding 4 px cho chiều cao 30 px; sau sửa DevTools đo 46 px tại 390 px | Mọi bề rộng từ 320 px; đã sửa |
| Ảnh không co giãn (`css/style.css`, dòng 22-25) | Thấy mục `anh_co_gian_s11()` đạt; mọi img có src, alt, width, height hợp lệ | Không xác nhận được trực tiếp do W3C bị Cloudflare chặn | Quy tắc `max-width: 100%; height: auto` đang thắng | Giữ ở 390, 768, 1024, 1280 px |
| Tỷ lệ số thẻ theo bề rộng (`css/style.css`, dòng 103-107, 176-189, 191-216) | Thấy mục kiểm quy tắc mobile-first, điểm ngắt và thứ tự khối đạt | Không xác nhận được trực tiếp do W3C bị Cloudflare chặn | Quy tắc gốc 100%; khối 768 px cơ sở 40%; khối 1024 px cơ sở 30%; DevTools đo 1/2/3 thẻ | Giữ tại 390/768/1024/1280 px |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Không dùng AI trong quá trình soát bài lần này.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Không có đề xuất AI.
- Đề xuất tôi loại, và vì sao: Không có đề xuất AI.

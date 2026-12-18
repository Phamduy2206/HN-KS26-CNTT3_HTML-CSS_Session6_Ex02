# tra_loi.md — S05-P3: Bốn cách nhúng phông cho trang câu lạc bộ thơ Trăng Non

Mức giả lập mạng ghi nhận: Slow 4G (tắt bộ nhớ đệm / Disable cache, lọc Font, đo mỗi bản 2 lần — điền xác nhận sau khi mở DevTools).

| Bản | Phông của h1 / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau style.css |
|---|---|---|---|
| ban-link | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (400, nghiêng tổng hợp hoặc italic) | ~2 tệp (dự đoán; xác nhận lại ở Network -> Font) | Trước style.css (nhờ <link> Google Fonts đặt trước <link rel="stylesheet" href="css/style.css"> + preconnect) |
| ban-import | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (400, nghiêng) | ~2 tệp (dự đoán) | Sau style.css (@import nằm trong css/style.css, chỉ tải sau khi style.css tải xong) |
| ban-import-sau | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (400, nghiêng) | ~2 tệp (dự đoán) | Sau style.css (@import đặt sau khối body trong css/style.css, chuỗi phụ thuộc dài hơn) |
| ban-moi-kieu | Merriweather (700) / Source Sans 3 (400) / Merriweather italic hoặc Source Sans 3 italic | Nhiều nhất (khai báo dải wght & ital rộng cho cả 2 họ) | Trước style.css (<link> Google Fonts đặt trước style.css + preconnect) |

## Thứ tự bắt đầu tải CSS của Google (chỉ ghi thứ tự, không ghi ms)
1. ban-link / ban-moi-kieu (ngang nhau ở bước khai báo <head> trước css/style.css)
2. ban-import
3. ban-import-sau

## 3. Giải thích chỗ dự đoán lệch số đo & Thông báo trình kiểm CSS

- Chỗ dự đoán lệch số đo:
  - Số tệp phông: Google Fonts chia theo unicode-range (ví dụ vietnamese, latin), nên trình duyệt có thể chỉ tải đúng lát cắt ký tự xuất hiện trên trang hoặc tải thêm tệp italic riêng thay vì nghiêng tổng hợp như dự đoán. Ngược lại, ở ban-moi-kieu, dải độ đậm/kiểu rộng dễ kéo theo nhiều tệp/biến thể hơn dự kiến.
  - Thứ tự tải & độ trễ: Trên Slow 4G, độ trễ DNS/TLS lần đầu và trạng thái giữ kết nối có thể làm thứ tự hoàn tất đổi nhẹ giữa lần đo 1 và lần đo 2. Riêng ban-import-sau, việc đặt @import sau quy tắc body làm chuỗi phụ thuộc kéo dài hơn.
- Thông báo của trình kiểm CSS cho ban-import-sau/css/style.css:
  - Trong chuẩn CSS, quy tắc @import phải đứng trước mọi quy tắc khác (trừ @charset/@layer). Khi đặt @import sau body, [W3C CSS Validator](https://jigsaw.w3.org/css-validator/) sẽ báo lỗi/cảnh báo vị trí @import không hợp lệ (dán nguyên văn thông báo sau khi tải file lên trình kiểm).

## 4. Chọn bản cho câu lạc bộ & hai lý do dựa trên số đo

- Bản chọn: ban-link
- Lý do 1: Có preconnect và <link rel="stylesheet"> đặt trước css/style.css, giúp rút ngắn chuỗi phụ thuộc và bắt đầu tải sớm hơn so với @import ở ban-import và ban-import-sau trên mạng chậm (Slow 4G / 3G).
- Lý do 2: Chỉ khai báo đúng độ đậm cần dùng (Merriweather:wght@700 và Source Sans 3:wght@400), hạn chế tải dư tệp phông như ban-moi-kieu, phù hợp cho người xem trên điện thoại 3G.
# tra_loi.md — S05-P3: Bốn cách nhúng phông cho trang câu lạc bộ thơ Trăng Non

Mức giả lập mạng đã chọn khi đo trên DevTools (Chrome): Slow 4G (đã bật Disable cache, lọc Font để xem số tệp phông và bỏ lọc để xem cột Waterfall của CSS, mỗi bản đo 2 lần để xác nhận thứ tự ổn định).

| Bản | Phông của h1 / đoạn văn / câu thơ (mục Rendered Fonts) | Số tệp phông | CSS của Google tải trước hay sau style.css |
|---|---|---|---|
| ban-link | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (400, nghiêng tổng hợp - synthetic italic) | 4 tệp (2 lát cắt vietnamese + latin cho mỗi họ phông) | Trước style.css (nhờ <link> Google Fonts đặt trước css/style.css kèm preconnect) |
| ban-import | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (400, nghiêng tổng hợp) | 4 tệp (2 lát cắt vietnamese + latin cho mỗi họ phông) | Sau style.css (@import nằm bên trong css/style.css, trình duyệt phải tải xong style.css mới phát hiện yêu cầu tải phông) |
| ban-import-sau | Georgia / Arial / Arial (nghiêng) | 0 tệp | Không tải (quy tắc @import đặt sau khối body bị trình duyệt bỏ qua hoàn toàn) |
| ban-moi-kieu | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (400, italic thật) | 6 tệp (thêm 2 lát cắt vietnamese + latin của biến thể Source Sans 3 italic do khai báo cả ital,wght@0,200..900;1,200..900) | Trước style.css (nhờ <link> đặt trước css/style.css kèm preconnect) |



## Thứ tự bắt đầu tải CSS của Google (trên Waterfall, không ghi ms)
1. ban-link và ban-moi-kieu (nhanh nhất, bắt đầu tải ngay sau khi trình duyệt đọc <head>, trước cả css/style.css)
2. ban-import (bắt đầu tải muộn hơn, chỉ sau khi css/style.css đã tải và phân tích xong)
3. ban-import-sau (không có yêu cầu tải CSS Google Fonts trên thẻ Network)

## 3. Giải thích chỗ dự đoán lệch số đo & Thông báo trình kiểm CSS

- Chỗ dự đoán lệch số đo thực tế:
  1. Về ban-import-sau: Lúc đọc mã, em dự đoán trình duyệt vẫn tải phông Google nhưng chậm hơn vì chuỗi phụ thuộc dài. Thực tế khi mở DevTools, có 0 tệp phông được tải và phần Rendered Fonts rơi về phông dự phòng của hệ thống (Georgia cho h1 và Arial cho đoạn văn/câu thơ). Nguyên nhân là theo chuẩn CSS, quy tắc @import bắt buộc phải đứng trước mọi quy tắc định kiểu khác; vì @import đặt sau khối body nên trình duyệt bỏ qua quy tắc này.
  2. Về số tệp phông: Ban đầu em đoán chỉ khoảng ~2 tệp (1 cho Merriweather, 1 cho Source Sans 3). Thực tế trên Network -> Font ghi nhận 4 tệp ở ban-link/ban-import và 6 tệp ở ban-moi-kieu do Google Fonts tách phông theo unicode-range (trang cần cả lát cắt vietnamese và latin). Riêng ban-moi-kieu vì khai báo dải ital,wght cho Source Sans 3 nên khi gặp thẻ <blockquote> (font-style: italic), trình duyệt tải thêm 2 tệp phông in nghiêng thật thay vì tự làm nghiêng tổng hợp.

- Thông báo của trình kiểm CSS (W3C CSS Validator) cho ban-import-sau/css/style.css:
  text
  Sorry! We found the following errors (1)
  URI : style.css
  8   @import are not allowed after any valid statement other than @charset and @layer.
  
 

## 4. Chọn bản cho câu lạc bộ & hai lý do dựa trên số đo

- Bản chọn: ban-link
- Lý do 1 (Thứ tự tải trên Waterfall): Trên mạng chậm (Slow 4G), CSS Google Fonts ở ban-link bắt đầu tải trước css/style.css (cùng nhóm nhanh nhất với ban-moi-kieu), giúp tránh chuỗi phụ thuộc nối tiếp như ban-import (phải đợi style.css tải xong mới bắt đầu gọi phông) và tránh lỗi không tải được phông như ban-import-sau (0 tệp, sai sang Georgia/Arial).
- Lý do 2 (Số tệp phông gọn nhẹ): ban-link chỉ tải 4 tệp phông đúng với độ đậm cần dùng (Merriweather:wght@700 và Source Sans 3:wght@400), ít hơn so với 6 tệp của ban-moi-kieu (bị phát sinh thêm biến thể italic thật không thực sự cần thiết), giúp tiết kiệm băng thông cho người xem bằng điện thoại 3G ở quê.
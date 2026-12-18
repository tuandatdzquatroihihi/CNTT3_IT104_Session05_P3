# Bài làm P3: Bốn cách nhúng phông

## 1. Dự đoán trước khi mở trình duyệt

- `ban-link`: `h1` dùng Merriweather 700, đoạn văn & câu thơ dùng Source Sans 3; tải 2 tệp phông; Google CSS tải trước `style.css`.
- `ban-import`: Phông hiển thị như `ban-link`; tải 2 tệp*; Google CSS tải sau `style.css`.
- `ban-import-sau`: Nghĩ `@import` đặt sau `body` vẫn chạy nên hiển thị như `ban-import`; tải 2 tệp; Google CSS tải sau `style.css`.
- `ban-moi-kieu`: `h1` dùng Merriweather 700, đoạn văn dùng Source Sans 3 thường, câu thơ dùng Source Sans 3 nghiêng; tải nhiều tệp** (khoảng 10+ tệp vì URL xin nhiều độ đậm); Google CSS tải trước `style.css`.

## 2. Kết quả đo trên trình duyệt

- Điều kiện đo: Chrome DevTools thẻ Network (bật **Disable cache**, lọc **Font**, bật giả lập mạng chậm ở mức **Slow 4G**), đo **2 lần** mỗi bản (cả 2 lần đều cho kết quả giống nhau).

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (nghiêng giả) | 6 tệp (~153 KB) | Tải trước / song song với `style.css` |
| `ban-import` | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (nghiêng giả) | 6 tệp (~153 KB) | Tải sau khi `style.css` tải xong |
| `ban-import-sau` | Georgia + Times New Roman / Arial / Arial Italic (phông hệ thống) | 0 tệp | Không tải CSS của Google |
| `ban-moi-kieu` | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 Italic (nghiêng thật) | 9 tệp (~382 KB) | Tải trước / song song với `style.css` |

## 3. Giải thích chỗ dự đoán lệch số đo & Kiểm tra CSS

- `ban-link` và `ban-import` tải 6 tệp thay vì 2 tệp: Google Fonts tách mỗi phông theo `unicode-range`, nên trang tiếng Việt tải đủ 3 phần (`vietnamese`, `latin-ext`, `latin`) cho mỗi phông (3 + 3 = 6 tệp `.woff2`). Ngoài ra câu thơ in nghiêng bị trình duyệt làm nghiêng giả từ bản thường vì URL không xin kiểu `ital`.
- `ban-moi-kieu` tải 9 tệp thay vì tất cả độ đậm: Trình duyệt chỉ tải phần thực sự dùng trên trang (3 tệp Merriweather 700 + 3 tệp Source Sans 3 thường + 3 tệp Source Sans 3 nghiêng thật cho `blockquote`), nhưng vì là variable font nên dung lượng nặng tới ~382 KB.
- `ban-import-sau` tải 0 tệp: Theo chuẩn CSS, `@import` đặt sau khối `body { ... }` là sai vị trí nên trình duyệt bỏ qua hoàn toàn; toàn trang rơi về phông dự phòng (`Arial`, còn `h1` dùng `Georgia` xen `Times New Roman` ở chữ tiếng Việt có dấu vì `Georgia` thiếu ký tự).

Thông báo từ trình kiểm CSS W3C khi nộp `ban-import-sau/css/style.css` (lỗi ở dòng 8):
> `@import are not allowed after any valid statement other than @charset and @import.`

## 4. Chọn bản cho câu lạc bộ

Chọn `ban-link` vì 2 lý do dựa trên số đo:
1. Nhẹ và ít tệp hơn: Chỉ tải 6 tệp (~153 KB) so với 9 tệp (~382 KB) của `ban-moi-kieu` (nhẹ hơn ~2,5 lần), giúp người dùng 3G ở quê tải nhanh và tiết kiệm dung lượng.
2. Không bị trễ nối tiếp: Nhờ dùng `<link>` (kèm `preconnect`), Google CSS tải song song ngay cùng `style.css`, không phải chờ `style.css` tải xong mới gọi như `ban-import` (và không bị lỗi mất phông như `ban-import-sau`).

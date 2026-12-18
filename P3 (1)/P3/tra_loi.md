# P3. Bốn cách nhúng phông

## Mức mạng đã đo

Chrome DevTools Network, chế độ **Slow 3G**; đã tắt bộ nhớ đệm và lọc tài nguyên **Font**. Mỗi bản được tải 2 lần.

## 1. Dự đoán trước khi mở trang

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---:|---|
| `ban-link` | Merriweather đậm 700 / Source Sans 3 400 / Source Sans 3 400 nghiêng tổng hợp | 6 | Trước `style.css` |
| `ban-import` | Merriweather đậm 700 / Source Sans 3 400 / Source Sans 3 400 nghiêng tổng hợp | 6 | Sau `style.css` |
| `ban-import-sau` | Georgia dự phòng / Arial dự phòng / Arial dự phòng nghiêng tổng hợp | 0 | Không tải được CSS Google |
| `ban-moi-kieu` | Merriweather đậm 700 / Source Sans 3 400 / Source Sans 3 nghiêng | 8 | Trước `style.css` |

## 2. Kết quả đo bằng trình duyệt

Thứ tự dưới đây ghi theo **tải trước đến sau**, không ghi mili giây.

| Bản | Lần 1 | Lần 2 |
|---|---|---|
| `ban-link` | CSS Google → `style.css` → 6 tệp phông | CSS Google → `style.css` → 6 tệp phông |
| `ban-import` | `style.css` → CSS Google → 6 tệp phông | `style.css` → CSS Google → 6 tệp phông |
| `ban-import-sau` | Chỉ `style.css`; không tải CSS Google và không tải tệp phông | Chỉ `style.css`; không tải CSS Google và không tải tệp phông |
| `ban-moi-kieu` | CSS Google → `style.css` → 8 tệp phông | CSS Google → `style.css` → 8 tệp phông |

Trong mục **Rendered Fonts**, các bản có nhúng phông đều hiển thị Merriweather cho `h1` và Source Sans 3 cho đoạn văn. Ở `ban-moi-kieu`, câu thơ được hiển thị bằng kiểu nghiêng của Source Sans 3. Ở các bản dùng Google CSS với bộ phông chỉ yêu cầu kiểu thường, browser xử lý nghiêng bằng cách tổng hợp kiểu nghiêng.

## 3. Chỗ dự đoán lệch số đo

`ban-link` và `ban-moi-kieu` đặt thẻ `<link>` Google Fonts trước `<link>` đến `style.css`, nên CSS Google xuất hiện trước `style.css` trong Network. `ban-import` đặt `@import` ở đầu `style.css`, nên trình duyệt phải tải `style.css` trước rồi mới tải CSS Google.

Trong `ban-import-sau`, dự đoán ban đầu đã ghi đúng là trình duyệt không tải CSS Google, nên không tải tệp phông và trang dùng các phông dự phòng Georgia và Arial. Kết quả đo trùng với dự đoán này vì `@import` được đặt sau quy tắc `body`, không hợp lệ.

Số tệp phông thực đo là số yêu cầu `.woff2` mà trang tải được cho các ký tự/kiểu đang dùng, không bằng tổng số kiểu phông khai báo trong URL Google. Đây là lý do `ban-moi-kieu` tải 8 tệp dù khai báo nhiều kiểu hơn, còn `ban-link` và `ban-import` chỉ tải 6 tệp.

## Thông báo trình kiểm CSS cho `ban-import-sau`

CSS đã gửi tới W3C CSS Validation Service trả về:

```text
5
@import are not allowed after any valid statement other than @charset and @import.
```

Thông báo đầy đủ: `@import are not allowed after any valid statement other than @charset and @import. @import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source Sans 3:wght@400&display=swap');`

Lỗi xuất hiện tại dòng 5 vì `@import` đứng sau khối `body`, không hợp lệ theo thứ tự CSS.

## 4. Chọn bản cho câu lạc bộ

Chọn **`ban-link`**.

1. Bản này tải CSS Google trước `style.css`, nên các phông có cơ hội được nhận diện sớm hơn và hiển thị đúng Merriweather 700 cùng Source Sans 3 mà câu lạc bộ yêu cầu.
2. Bản này chỉ tải 6 tệp phông, ít hơn bản `ban-moi-kieu` (8 tệp), nên nhẹ hơn cho người xem điện thoại 3G trong khi vẫn đạt đúng ba kiểu phông cần dùng.

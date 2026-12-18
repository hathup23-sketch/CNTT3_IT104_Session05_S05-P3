## P3. Bốn cách nhúng phông cho trang câu lạc bộ thơ

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: phông web, chọn độ đậm, nhúng bằng `link` và `@import`, danh sách dự phòng (Lesson 04)

**Bối cảnh.** Câu lạc bộ thơ Trăng Non chọn Merriweather đậm 700 cho tiêu đề và Source Sans 3 cho thân bài. Bốn thành viên mỗi người nhúng một kiểu, trang trông gần giống nhau trên máy họ. Chủ nhiệm cần chọn một bản để đưa lên mạng, cho người xem bằng điện thoại 3G ở quê.

**Yêu cầu.** Đọc bốn thư mục `ban-link`, `ban-import`, `ban-import-sau`, `ban-moi-kieu` (mỗi thư mục một `index.html` và `css/style.css`), chưa mở trình duyệt:

1. Dự đoán với từng bản: tiêu đề `h1`, đoạn văn, câu thơ in nghiêng vẽ bằng phông nào; tải bao nhiêu tệp phông; CSS của Google bắt đầu tải trước hay sau khi `style.css` tải xong.
2. Mở từng bản bằng trình duyệt, đo: thẻ Network (tắt bộ nhớ đệm, lọc Font, xem cột Waterfall); mục Rendered Fonts. Mạng trường nhanh nên Waterfall của các bản gần như không khác nhau: trước khi đo, bật giả lập mạng chậm ở ô "No throttling" của thẻ Network (chọn Slow 4G, hoặc 3G nếu bản Chrome của bạn đặt tên khác). Đo mỗi bản 2 lần và ghi mức mạng đã chọn.
3. Giải thích chỗ dự đoán lệch số đo. Gửi `css/style.css` của bản `ban-import-sau` cho trình kiểm CSS, chép thông báo.
4. Chọn một bản cho câu lạc bộ, nêu hai lý do dựa trên số đo.

Tệp phát: `P3.zip` (link sẽ gắn trên LMS).

**Đầu vào.** Thư mục `P3` (cần mạng).

**Đầu ra.** `tra_loi.md` với bảng dưới và câu trả lời ý 3, 4. Số mili giây đổi theo mạng: không cần ghi, chỉ ghi thứ tự.

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | ... | ... | ... |

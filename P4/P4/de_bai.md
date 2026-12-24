## P4. Phản biện tệp CSS do AI viết cho nhà hát rối nước

- Mức: Phân tích (nâng cao, tùy chọn)
- Mức AI: AI-2 (được nhờ AI giải thích hiện tượng và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng bằng công cụ và ghi vào nhật ký; tự tìm lỗi trước, chỉ hỏi AI về hiện tượng bạn đã thấy, không dán cả tệp CSS hay HTML rồi nhờ AI tìm lỗi)
- Kiến thức: cả ba lesson của buổi

**Bối cảnh.** Nhà hát rối nước Tre Xanh gửi trợ lý AI các yêu cầu trong `yeu_cau_gui_ai.md` và nhận về `css/style.css`. Trên màn hình máy tính, trang trông gọn gàng nên nhà hát định đưa lên mạng ngay. Khách của nhà hát dùng cả điện thoại lẫn máy tính, có người dùng bàn phím. Nhà hát nhờ bạn soát trước.

**Yêu cầu.** Tệp có một số vấn đề thuộc phạm vi buổi học; đề không nói bao nhiêu và ở đâu.

1. Tự soát trước, rồi mới hỏi AI (nếu cần) về từng hiện tượng đã thấy. Soát bằng ít nhất bốn cách: trình kiểm W3C cho HTML và CSS; chế độ thiết bị ở 390 px, 768 px và 1280 px; bấm phím Tab từ đầu trang; so thứ tự chữ từ trái sang phải với thứ tự trong HTML. Đối chiếu từng ý của yêu cầu.
2. Với mỗi vấn đề: chỉ ra dòng, nêu hậu quả với khách, sửa trong tệp (không sửa HTML).
3. Ghi nhật ký giữ - sửa - loại bỏ, ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn đã soát và thấy đúng.

Tệp phát: `P4.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `index.html`, `css/style.css`, `yeu_cau_gui_ai.md` trong thư mục `P4`.

**Đầu ra.** `css/style.css` đã sửa và `nhat_ky.md` theo mẫu, dòng đầu là ví dụ:

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `.site-header { display: flex; flex-wrap: wrap; ... }` (dòng 14-22) | Giữ | Đúng ý 2 của yêu cầu: hai khối ra hai mép, xuống dòng khi hẹp | Ở 1280 px tên nhà hát và điều hướng cùng một hàng; ở 390 px điều hướng xuống dòng dưới, không cuộn ngang |
| ... | Giữ, Sửa hoặc Loại bỏ | ... | Thông báo của trình kiểm, tọa độ trong DevTools, thứ tự khi bấm Tab |

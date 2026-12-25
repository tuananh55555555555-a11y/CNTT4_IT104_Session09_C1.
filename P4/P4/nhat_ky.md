# Nhật ký soát CSS – P4

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
| --- | --- | --- | --- |
| `.site-header` (dòng 14–21) | Giữ | Đáp ứng ý 2: Flex đặt tên nhà hát và điều hướng ở hai phía; `flex-wrap: wrap` cho phép xuống hàng; `align-items: center` căn giữa theo chiều dọc. | Đối chiếu cấu trúc CSS: `justify-content: space-between`, `flex-wrap: wrap`, `align-items: center`. Cần xác nhận tọa độ thực tế ở 390, 768 và 1280 px trong DevTools. |
| `body` và `.site-name` (dòng 5–13, 23–29) | Giữ | Đúng ý 1: Nunito Sans dùng cho chữ thường; Lora đậm dùng cho tên nhà hát; màu nền và chữ được khai báo rõ. | Đối chiếu các khai báo phông và màu trong CSS; chưa có kết quả đo tương phản bằng công cụ trong lượt này. |
| `flex-direction: row-reverse` (dòng 34 bản gốc) | Loại bỏ | Đảo thứ tự hiển thị các liên kết so với HTML. Khách nhìn thấy thứ tự ngược, trong khi thứ tự Tab vẫn theo DOM, gây lệch giữa thao tác nhìn và bàn phím. | Trong HTML, thứ tự là Trang chủ → Suất diễn → Giá vé → Đặt vé. Quy tắc cũ đảo chiều hiển thị; đã bỏ và thay bằng `row` ở dòng 34. |
| `.site-nav ul` (dòng 32–40) | Sửa | Cần giữ thứ tự hiển thị trùng thứ tự HTML và thứ tự Tab. | CSS sau sửa dùng `flex-direction: row`; HTML giữ nguyên thứ tự bốn thẻ `a`. Cần bấm Tab trên trình duyệt để xác nhận thực tế. |
| `.show-list` – `justify-content: space-between` (dòng 67 bản gốc) | Sửa | Dàn đều khoảng trống theo từng hàng làm các cột ở hàng cuối không thẳng với hàng trên. | Đã đổi thành `justify-content: flex-start`; khoảng cách giữa thẻ vẫn do `gap: 1rem` đảm nhiệm. |
| `.show-list` – `align-items: flex-start` (dòng 68 bản gốc) | Sửa | Các thẻ cùng hàng có thể giữ chiều cao riêng theo nội dung, không đáp ứng ý 5. | Đã đổi thành `align-items: stretch` ở dòng 68 để các thẻ trong cùng một hàng kéo giãn theo chiều cao lớn nhất của hàng. |
| `.show-list` và `.show-card` (dòng 64–78) | Giữ | `flex-wrap: wrap`, `gap: 1rem` và `flex-basis: 20rem` phù hợp yêu cầu thẻ có cơ sở rộng 20rem, tự xuống dòng và có khoảng cách 1rem. | Đối chiếu mã CSS. Cần kiểm tra kích thước hộp thực tế và cuộn ngang ở cả 390, 768 và 1280 px. |

## Phạm vi kiểm chứng còn phải thực hiện

- **W3C HTML:** chưa gửi `index.html` lên Nu HTML Checker trong lượt này; không ghi nhận kết quả Đạt.
- **W3C CSS:** chưa gửi `css/style.css` lên CSS Validator trong lượt này; không ghi nhận kết quả Đạt.
- **Responsive:** chưa có số đo DevTools ở 390 px, 768 px và 1280 px. Cần xác nhận trang không cuộn ngang, số cột và chiều cao thẻ.
- **Bàn phím:** thứ tự dự kiến theo DOM là Trang chủ → Suất diễn → Giá vé → Đặt vé; cần bấm Tab từ đầu trang để xác nhận focus thực tế.
- **Thứ tự thị giác:** sau sửa, `flex-direction: row` làm thứ tự hiển thị đi từ trái sang phải theo thứ tự HTML; cần đối chiếu trực tiếp trên trình duyệt.

Không sửa `index.html`. Nhật ký phân biệt rõ điều đã đối chiếu từ mã và các phép kiểm tra trình duyệt/W3C chưa thực hiện; không dùng kết quả giả định thay cho bằng chứng đo thực tế.

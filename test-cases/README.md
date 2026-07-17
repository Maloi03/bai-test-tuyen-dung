# Test cases

Đặt file test case của bạn trong thư mục này.

## File mẫu

- **`template-test-cases.md`** — mẫu Markdown, mỗi test case một khối. Dễ đọc trực tiếp trên GitHub.
- **`template-test-cases.csv`** — mẫu CSV, mở được bằng Excel hoặc Google Sheets. GitHub cũng render CSV thành bảng.

Chọn một định dạng bạn thấy thoải mái nhất. Nếu làm bằng Excel, cứ commit file `.xlsx` lên — nhưng nên kèm thêm bản CSV hoặc Markdown để chúng tôi xem nhanh được ngay trên GitHub mà không phải tải về.

## Gợi ý đặt tên file

```
test-cases-tao-su-kien.md
```

## Quy ước Test Case ID

Gợi ý dùng `TC_CE_001`, `TC_CE_002`... (`CE` = Create Event). Bạn dùng quy ước khác cũng được, miễn nhất quán trong toàn bộ bài.

## Vài vùng đáng cân nhắc khi kiểm thử

Đây **không** phải checklist bắt buộc, cũng không phải đáp án. Chỉ là vài hướng để bạn khỏi bí lúc bắt đầu — phần giá trị nhất của bài là những vùng bạn tự nghĩ ra mà danh sách này không có:

- Luồng tạo sự kiện thành công với dữ liệu hợp lệ đầy đủ
- Các trường bắt buộc khi để trống
- Ràng buộc về thời gian sự kiện (bắt đầu, kết thúc, thời điểm trong quá khứ)
- Giới hạn độ dài và ký tự đặc biệt ở các trường nhập liệu
- Upload ảnh: định dạng, dung lượng, tỷ lệ
- Hành vi khi người dùng rời trang giữa chừng
- Phân quyền: ai được phép tạo sự kiện
- Hiển thị trên màn hình nhỏ

Nhắc lại: chất lượng hơn số lượng. 6 test case sắc sảo tốt hơn 10 test case dàn trải.

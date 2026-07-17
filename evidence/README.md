# Evidence

Đặt ảnh chụp màn hình, video, file log minh chứng cho test case hoặc bug report của bạn ở đây.

## Gợi ý đặt tên

```
bug-001-screenshot.png
tc-ce-003-ket-qua.png
```

Tên file nên trỏ được về test case hoặc bug tương ứng, để người đọc không phải đoán.

## Cách nhúng vào Markdown

Từ `bug-reports/bug-001.md`:

```markdown
![Thông báo lỗi tại trường thời gian](../evidence/bug-001-screenshot.png)
```

Từ `README.md` ở gốc repo:

```markdown
![Thông báo lỗi tại trường thời gian](evidence/bug-001-screenshot.png)
```

## Lưu ý

- Ảnh nên có kích thước hợp lý (dưới ~1 MB mỗi file). Nếu quay video dài, cân nhắc upload lên Google Drive/Loom rồi để link — nhớ mở quyền xem cho người có link.
- **Che các thông tin nhạy cảm** trong ảnh: email cá nhân, số điện thoại, token, mật khẩu.
- Nếu bạn không có ảnh nào cần nộp, cứ để trống thư mục này.

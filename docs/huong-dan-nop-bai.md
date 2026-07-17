# Hướng dẫn nộp bài

## Bước 1 — Tạo repo của riêng bạn từ template

**Cách khuyến nghị:** ở trang repo này, bấm nút **Use this template** → **Create a new repository**.

- Đặt tên repo tuỳ ý, ví dụ `qa-assignment-nguyenvana`.
- Chọn **Public** — chúng tôi cần xem được bài mà không phải đăng nhập.

**Nếu bạn không thấy nút đó:** fork repo, hoặc tải file ZIP rồi tự tạo repo mới và copy nội dung vào. Cách nào cũng được.

## Bước 2 — Clone về máy

```bash
git clone https://github.com/<tài-khoản-của-bạn>/<tên-repo>.git
cd <tên-repo>
```

## Bước 3 — Làm bài

1. Viết test case, đặt file trong `test-cases/`.
   - Markdown: copy `template-test-cases.md` rồi sửa.
   - CSV/Excel: copy `template-test-cases.csv`, mở bằng Excel hoặc Google Sheets. Nếu nộp `.xlsx` thì commit thẳng file đó lên cũng được.
2. Nếu phát hiện bug, copy `bug-reports/template-bug-report.md` thành `bug-reports/bug-001.md`, `bug-002.md`... và điền vào.
3. Ảnh chụp màn hình, video minh chứng đặt trong `evidence/`.
4. Copy nội dung `SUBMISSION_TEMPLATE.md` đè lên `README.md` ở gốc repo, rồi điền đầy đủ.

## Bước 4 — Commit và push

```bash
git add .
git commit -m "Bài test QA - chức năng tạo sự kiện"
git push origin main
```

## Bước 5 — Gửi link

Trả lời email tuyển dụng, kèm:

- Đường dẫn repository (ví dụ `https://github.com/nguyenvana/qa-assignment-nguyenvana`)
- Thời gian bạn đã dành cho bài này (ước lượng thôi, không ảnh hưởng kết quả — chúng tôi hỏi để hiệu chỉnh độ khó của đề)

## Checklist trước khi gửi

- [ ] Repo ở chế độ **Public** (thử mở link ở cửa sổ ẩn danh để chắc chắn)
- [ ] Có từ 5 đến 10 test case
- [ ] Mỗi test case có đủ 6 trường bắt buộc
- [ ] `README.md` đã được thay bằng nội dung nộp bài, không còn là README của template
- [ ] Đã ghi rõ cách tiếp cận, giả định, và bug (nếu có)
- [ ] Ảnh minh chứng hiển thị được trên GitHub (nếu có nhúng)

## Câu hỏi thường gặp

**Tôi có bắt buộc dùng đúng cấu trúc thư mục này không?**
Không. Đây là gợi ý để bạn đỡ mất công dựng. Nếu bạn có cách tổ chức tốt hơn, cứ làm và giải thích ngắn gọn trong README.

**Tôi có cần viết automation test không?**
Không. Đây là bài kiểm tra tư duy thiết kế test case thủ công.

**Tôi không tạo được sự kiện trên staging vì lỗi/chặn đăng ký thì sao?**
Ghi lại chính xác hiện tượng đó (kèm ảnh chụp màn hình) như một phát hiện trong bài, rồi email cho chúng tôi. Việc môi trường trục trặc không phải lỗi của bạn.

**Tôi có được dùng AI hỗ trợ không?**
Được, miễn là bạn hiểu và chịu trách nhiệm với những gì mình nộp. Chúng tôi sẽ trao đổi về bài làm ở vòng phỏng vấn, nên bạn cần giải thích được mọi lựa chọn trong đó.

**Tôi phát hiện hơn 10 test case đáng viết thì sao?**
Chọn 10 cái giá trị nhất và ghi chú trong README rằng bạn còn ý tưởng nào chưa viết. Biết ưu tiên cũng là một kỹ năng chúng tôi đánh giá.

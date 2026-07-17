# Đề bài — Tester / QA

## Bối cảnh

CheckEvent là nền tảng quản lý sự kiện. Một trong những luồng quan trọng nhất của sản phẩm là **tạo sự kiện** — nếu luồng này lỗi, ban tổ chức không thể bắt đầu bất cứ việc gì khác. Bạn sẽ kiểm thử chính chức năng này.

## Yêu cầu

### 1. Tìm hiểu quy trình tạo sự kiện

Đọc tài liệu chính thức: https://docs.checkevent.vn/vi/organizers/create-event

### 2. Kiểm tra thực tế trên môi trường staging

Truy cập: https://staging.checkevent.vn/create-event

Đây là môi trường staging, bạn cứ thoải mái tạo dữ liệu thử. Không cần lo làm hỏng dữ liệu thật.

### 3. Viết từ 5 đến 10 test case cho chức năng tạo sự kiện

Mỗi test case tối thiểu phải có:

| Trường | Mô tả |
| --- | --- |
| Test Case ID | Mã định danh duy nhất, ví dụ `TC_CE_001` |
| Test Scenario | Kịch bản đang kiểm thử |
| Preconditions | Điều kiện cần có trước khi chạy |
| Test Steps | Các bước thực hiện, đánh số rõ ràng |
| Test Data | Dữ liệu đầu vào cụ thể |
| Expected Result | Kết quả mong đợi |

Định dạng: **Markdown, CSV hoặc Excel** — tuỳ bạn chọn. Đặt file trong thư mục `test-cases/`. Có sẵn file mẫu ở đó cho cả Markdown và CSV, bạn dùng hay tự làm theo cách của mình đều được.

> Chúng tôi quan tâm chất lượng hơn số lượng. 6 test case sắc sảo, có chủ đích tốt hơn 10 test case chỉ khác nhau vài chữ.

### 4. Viết README nộp bài

Thay nội dung `README.md` ở gốc repo của bạn bằng khung trong [SUBMISSION_TEMPLATE.md](SUBMISSION_TEMPLATE.md), gồm 3 phần:

- **Cách tiếp cận khi thiết kế test case** — bạn dựa trên kỹ thuật gì, ưu tiên vùng nào trước và vì sao.
- **Giả định hoặc điểm chưa rõ trong requirement** — chỗ nào tài liệu không nói rõ, bạn đã giả định thế nào để làm tiếp.
- **Vấn đề hoặc bug phát hiện được** trong quá trình kiểm tra, nếu có.

Phần bug (nếu có) mô tả chi tiết trong `bug-reports/`, README chỉ cần tóm tắt và trỏ link sang.

## Cách nộp bài

Xem chi tiết trong [docs/huong-dan-nop-bai.md](docs/huong-dan-nop-bai.md). Tóm tắt:

1. Tạo **repository public** của bạn từ template này (**Use this template** → **Create a new repository**).
2. Push toàn bộ test case và README đã hoàn thiện lên đó.
3. Gửi lại đường dẫn repository qua email.

## Thời hạn

Hoàn thành và gửi lại trong vòng **24 giờ** kể từ khi nhận bài test.

Nếu bạn cần thêm thời gian vì lý do cá nhân, cứ báo trước — chúng tôi linh động. Nộp muộn không báo mới là vấn đề.

## Vài lưu ý

- Không có đáp án đúng duy nhất. Chúng tôi đọc bài để hiểu **cách bạn tư duy**, không phải để so với một đáp án mẫu.
- Nếu bạn phát hiện một điểm mơ hồ trong requirement và ghi lại giả định của mình, đó là điểm cộng lớn.
- Không cần dùng công cụ automation. Đây là bài kiểm tra tư duy thiết kế test case, không phải bài code.
- Tiêu chí chấm bài được công khai tại [docs/tieu-chi-danh-gia.md](docs/tieu-chi-danh-gia.md) — bạn nên đọc trước khi làm.

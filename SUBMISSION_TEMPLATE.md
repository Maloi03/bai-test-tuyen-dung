# Bài test QA — [Họ và tên của bạn]

> Hướng dẫn: copy toàn bộ nội dung file này đè lên `README.md` ở gốc repo của bạn, rồi điền vào các phần bên dưới. Xoá hết phần chú thích trong ngoặc vuông và các dòng trích dẫn hướng dẫn như dòng này.

- **Ứng viên:** [Họ tên]
- **Vị trí:** Tester / QA
- **Ngày nộp:** [dd/mm/yyyy]
- **Chức năng kiểm thử:** Tạo sự kiện — https://staging.checkevent.vn/create-event

## 1. Cách tiếp cận khi thiết kế test case

[Bạn đã tiếp cận bài này thế nào? Ví dụ những điểm có thể nói tới:
- Bạn đọc tài liệu trước hay khám phá màn hình trước, và vì sao
- Bạn chia chức năng tạo sự kiện thành những vùng nào để kiểm thử
- Kỹ thuật thiết kế test case bạn dùng (equivalence partitioning, boundary value analysis, decision table, state transition...)
- Bạn ưu tiên kiểm thử vùng nào trước và dựa trên tiêu chí gì (rủi ro, tần suất dùng, mức ảnh hưởng...)
- Vùng nào bạn cố ý không kiểm thử trong phạm vi bài này, và vì sao]

## 2. Giả định và điểm chưa rõ trong requirement

[Liệt kê những chỗ tài liệu không nói rõ và cách bạn đã giả định để làm tiếp. Ví dụ trình bày:

| # | Điểm chưa rõ | Giả định của tôi | Ảnh hưởng tới test case nào |
| --- | --- | --- | --- |
| 1 | Tài liệu không nêu độ dài tối đa của tên sự kiện | Giả định giới hạn 255 ký tự theo thông lệ | TC_CE_004 |

Phần này rất quan trọng với chúng tôi. Nếu bạn không tìm thấy điểm nào chưa rõ, hãy nói rõ là bạn đã rà và thấy requirement đủ chi tiết.]

## 3. Danh sách test case

[Trỏ link tới file test case của bạn, ví dụ:]

- [test-cases/test-cases-tao-su-kien.md](test-cases/test-cases-tao-su-kien.md) — N test case

| ID | Test Scenario | Loại | Mức ưu tiên |
| --- | --- | --- | --- |
| TC_CE_001 | [tóm tắt] | Positive | High |
| TC_CE_002 | [tóm tắt] | Negative | Medium |

## 4. Bug và vấn đề phát hiện được

[Nếu có, tóm tắt ở đây và trỏ link sang báo cáo chi tiết trong `bug-reports/`:

| # | Tiêu đề | Mức độ | Chi tiết |
| --- | --- | --- | --- |
| 1 | [tóm tắt bug] | Major | [bug-reports/bug-001.md](bug-reports/bug-001.md) |

Nếu không phát hiện bug nào, ghi rõ: "Không phát hiện bug trong phạm vi đã kiểm thử" và nêu ngắn gọn bạn đã kiểm thử tới đâu.]

## 5. Môi trường kiểm thử

- **URL:** https://staging.checkevent.vn/create-event
- **Trình duyệt:** [ví dụ Chrome 131 trên macOS 15]
- **Thiết bị:** [Desktop / Mobile — nêu độ phân giải nếu có kiểm thử responsive]
- **Thời gian kiểm thử:** [dd/mm/yyyy]

## 6. Ghi chú thêm

[Tuỳ chọn. Bất cứ điều gì bạn muốn chúng tôi biết: hạn chế về thời gian, phần bạn muốn làm sâu hơn nếu có thêm thời gian, đề xuất cải thiện sản phẩm...]

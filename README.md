# Bài test QA — [Họ và tên của bạn]

> Hướng dẫn: copy toàn bộ nội dung file này đè lên `README.md` ở gốc repo của bạn, rồi điền vào các phần bên dưới. Xoá hết phần chú thích trong ngoặc vuông và các dòng trích dẫn hướng dẫn như dòng này.

- **Ứng viên:** [Ma Thị Lợi]
- **Vị trí:** Tester / QA
- **Ngày nộp:** [17/07/2026]
- **Chức năng kiểm thử:** Tạo sự kiện — https://staging.checkevent.vn/create-event

## 1. Cách tiếp cận khi thiết kế test case

Đầu tiên, em đọc tài liệu hướng dẫn tạo sự kiện để hiểu luồng nghiệp vụ và các chức năng chính của hệ thống. Sau đó, em trực tiếp thao tác trên màn hình tạo sự kiện để đối chiếu giữa tài liệu và thực tế, đồng thời phát hiện các trường hợp đặc biệt hoặc hành vi chưa được mô tả trong requirement.
em chia chức năng **Tạo sự kiện** thành các nhóm chức năng chính để kiểm thử:
- Thông tin cơ bản của sự kiện (Tên, thời gian, địa điểm, mô tả...)
- Upload Poster
- Quản lý vé (Loại vé, thời gian bán vé, số lượng...)
- Lưu Draft và Publish sự kiện
- Validation dữ liệu đầu vào
- Quan hệ phụ thuộc giữa các trường (Ví dụ: Tỉnh/Thành phố và Vị trí)
- Các tình huống bất thường (Duplicate Submit, Unsaved Changes, Concurrent Editing...)

Trong quá trình thiết kế test case, em áp dụng các kỹ thuật sau:
- **Equivalence Partitioning (Phân vùng tương đương):** Kiểm tra dữ liệu hợp lệ và không hợp lệ.
- **Boundary Value Analysis (Giá trị biên):** Áp dụng với các trường có giới hạn như thời gian, số lượng vé hoặc độ dài dữ liệu.
- **Error Guessing:** Thiết kế các trường hợp dễ phát sinh lỗi dựa trên kinh nghiệm như nhấn Submit nhiều lần, rời trang khi chưa lưu, upload file không hợp lệ...
- **Decision Table:** Xem xét các tổ hợp điều kiện liên quan đến cấu hình vé và thời gian bán vé.
- **State Transition:** Xem xét sự thay đổi trạng thái của sự kiện (Draft, Published...) và các thao tác chuyển đổi giữa các trạng thái.

em ưu tiên kiểm thử các chức năng có rủi ro cao và ảnh hưởng trực tiếp đến nghiệp vụ như tạo sự kiện, upload poster, tạo vé và các validation quan trọng. Sau đó mới kiểm thử các chức năng hỗ trợ như gợi ý địa điểm và trải nghiệm người dùng.

Trong phạm vi bài này, em chưa tập trung kiểm thử Performance, Security, Accessibility, Cross-browser và API vì đây là các phạm vi kiểm thử chuyên biệt, cần thêm tài liệu kỹ thuật hoặc môi trường phù hợp để thực hiện đầy đủ.
## 2. Giả định và điểm chưa rõ trong requirement

[Liệt kê những chỗ tài liệu không nói rõ và cách bạn đã giả định để làm tiếp. Ví dụ trình bày:

| # | Điểm chưa rõ | Giả định của em | Ảnh hưởng tới test case nào |
| --- | --- | --- | --- |
| 1 | Requirement chưa mô tả cơ chế chống nhấn Submit nhiều lần. | Giả định hệ thống có cơ chế chống Duplicate Request (disable nút Submit hoặc chỉ xử lý một request). | TC_CE_001 |
| 2 | Requirement chưa quy định thời gian bán vé có được sau thời gian kết thúc sự kiện hay không. | Giả định thời gian bán vé phải nằm trong khoảng thời gian hợp lệ của sự kiện. | TC_CE_002 |
| 3 | Requirement chưa đề cập cơ chế xử lý khi nhiều người cùng chỉnh sửa một Draft Event. | Giả định hệ thống sẽ phát hiện xung đột dữ liệu hoặc cảnh báo trước khi ghi đè. | TC_CE_004 |
| 4 | Requirement chưa mô tả mối quan hệ giữa trường **Tỉnh/Thành phố** và danh sách **Vị trí**. | Giả định danh sách Vị trí chỉ hiển thị các địa điểm thuộc tỉnh/thành phố đã chọn. | TC_CE_005 |
| 5 | Requirement chưa mô tả hành vi khi người dùng rời khỏi trang mà chưa lưu dữ liệu. | Giả định hệ thống sẽ hiển thị cảnh báo "Bạn có thay đổi chưa được lưu". | TC_CE_006 |
| 6 | Requirement chưa quy định nội dung và vị trí hiển thị của thông báo validation. | Giả định thông báo lỗi hiển thị gần trường dữ liệu bị lỗi để người dùng dễ nhận biết và sửa. | TC_CE_007 |

Phần này rất quan trọng với chúng tôi. Nếu bạn không tìm thấy điểm nào chưa rõ, hãy nói rõ là bạn đã rà và thấy requirement đủ chi tiết.]

## 3. Danh sách test case

[Trỏ link tới file test case của bạn, ví dụ:]

- [test-cases/test-cases-tao-su-kien.md](test-cases/test-cases-tao-su-kien.md) — N test case

| ID | Test Scenario | Loại | Mức ưu tiên |
| --- | --- | --- | --- |
| TC_CE_001 | Ngăn tạo trùng sự kiện khi người dùng nhấn Submit nhiều lần | Negative | High |
| TC_CE_002 | Kiểm tra thời gian bán vé sau khi sự kiện kết thúc | Negative | High |
| TC_CE_003 | Tạo sự kiện thành công bằng AI Import Poster | Positive | High |
| TC_CE_004 | Hai người dùng chỉnh sửa cùng một Draft trên hai tab | Negative | High |
| TC_CE_005 | Suggest danh sách vị trí theo tỉnh/thành phố đã chọn | Positive | Medium |
| TC_CE_006 | Rời trang khi chưa lưu dữ liệu | Negative | Medium |
| TC_CE_007 | Báo lỗi khi thêm vé nhưng thiếu tên loại vé | Negative | Medium |
| TC_CE_008 | Suggest vị trí theo keyword đã nhập | Positive | Medium |
| TC_CE_009 | Upload ảnh đúng định dạng | Positive | Medium |
| TC_CE_010 | Kiểm tra giá vé không chấp nhận số âm hoặc chữ cái | Negative | Medium |

## 4. Bug và vấn đề phát hiện được

[Nếu có, tóm tắt ở đây và trỏ link sang báo cáo chi tiết trong `bug-reports/`:

| # | Tiêu đề | Mức độ | Chi tiết |
| --- | --- | --- | --- |
| 1 | [Bug không up được ảnh đúng định dạng] | Major | [bug-reports/bug-001.md](bug-reports/bug-001.md) |
| 2 | [Bug không import được poster] | Major | [bug-reports/bug-002.md](bug-reports/bug-002.md) |

Nếu không phát hiện bug nào, ghi rõ: "Không phát hiện bug trong phạm vi đã kiểm thử" và nêu ngắn gọn bạn đã kiểm thử tới đâu.]

## 5. Môi trường kiểm thử

- **URL:** https://staging.checkevent.vn/create-event
- **Trình duyệt:** [ví dụ Chrome 131 trên macOS 15]
- **Thiết bị:** [Desktop / Mobile — nêu độ phân giải nếu có kiểm thử responsive]
- **Thời gian kiểm thử:** [17/07/2026]

## 6. Ghi chú thêm

[Tuỳ chọn. Bất cứ điều gì bạn muốn chúng tôi biết: hạn chế về thời gian, phần bạn muốn làm sâu hơn nếu có thêm thời gian, đề xuất cải thiện sản phẩm...]

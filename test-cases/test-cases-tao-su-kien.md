# Create Event Test Cases

- **Ứng viên:** [Ma Thị Lợi]
- **Chức năng:** Tạo sự kiện
- **URL:** https://staging.checkevent.vn/create-event
- **Tài liệu tham chiếu:** https://docs.checkevent.vn/vi/organizers/create-event
- **Ngày viết:** [17/07/2026]

## Bảng tổng hợp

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

---

## TC_CE_001 — Ngăn tạo trùng sự kiện khi người dùng nhấn Submit nhiều lần

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_001 |
| **Test Scenario** | Kiểm tra hệ thống không tạo nhiều sự kiện khi người dùng nhấn nút **Submit** liên tục trong điều kiện mạng chậm. |
| **Loại** | Negative |
| **Mức ưu tiên** | High |
| **Preconditions** | <ul><li>Người dùng đã đăng nhập bằng tài khoản Organizer.</li><li>Đã nhập đầy đủ thông tin hợp lệ.</li><li>Có thể mô phỏng mạng chậm bằng Chrome DevTools.</li></ul> |

### Test Steps

1. Truy cập chức năng **Tạo sự kiện** chọn **Tạo từ đầu**..
2. Nhập đầy đủ thông tin sự kiện.
3. Chuyển tốc độ mạng sang **Slow 3G**.
4. Nhấn nút **Submit** liên tục 5 lần.
5. Chờ hệ thống xử lý hoàn tất.
6. Kiểm tra danh sách sự kiện.

### Test Data

| Trường | Giá trị |
| --- | --- |
| Event Name | QA Meetup Hà Nội 2026 |
| Category | Meetup |
| Start Time | 20/08/2026 09:00 |
| End Time | 20/08/2026 17:00 |
| Ticket | Standard - Free |

### Expected Result

1. Chỉ tạo duy nhất một sự kiện.
2. Chỉ một request được xử lý thành công.
3. Nút **Submit** bị disable hoặc hiển thị loading sau lần nhấn đầu tiên.
4. Không có dữ liệu trùng trong danh sách sự kiện.

### Ghi chú / Giả định

- Giả định hệ thống có cơ chế chống duplicate request.
- Nếu tạo nhiều bản ghi giống nhau thì đây là bug có mức độ **High**.

---

## TC_CE_002 — Thời gian bán vé sau khi sự kiện kết thúc

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_002 |
| **Test Scenario** | Kiểm tra LOGIC thời gian bán vé khi người dùng nhập thời gian bán vé vượt thời gian của sự kiện. |
| **Loại** | Negative |
| **Mức ưu tiên** | High |
| **Preconditions** | Có sử dụng vé. |

### Test Steps

1. Truy cập chức năng **Tạo sự kiện** chọn **Tạo từ đầu**.
2. Nhập đầy đủ thông tin sự kiện.
3. Chọn loại vé.
4. Thêm tùy chọn thời gian bán vé.
5. Thiết lập thời gian bán vé sau thời gian kết thúc sự kiện.
6. Nhấn 'Lưu' vé.

### Test Data

| Trường | Giá trị |
| --- | --- |
| Thời gian sự kiện bắt đầu | 17/07/2026 00:00 |
| Thời gian sự kiện kết thúc | 18/07/2026 00:00 |
| Thời gian bán vé bắt đầu | 19/07/2026 00:00 |
| Thời gian bán vé kết thúc | 20/07/2026 00:00 |

### Expected Result

1. Hệ thống cảnh báo yêu cầu người dùng chỉnh sửa thời gian bán vé hoặc không cho phép lưu.

### Ghi chú / Giả định

- Requirement chưa mô tả quy tắc vế vé sự kiện.

---

## TC_CE_003 — Hệ thông tạo sự kiện thành công bằng import Poster

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_003 |
| **Test Scenario** | Kiểm tra khi AI nhận diện thông tin tiêu đề, thời gian, địa điểm sự kiện trên poster. |
| **Loại** | Positive |
| **Mức ưu tiên** | High |
| **Preconditions** | AI Import hoạt động bình thường. |

### Test Steps

1. Import Poster.
2. AI trả về thông tin tiêu đề, thời gian, địa điểm như trên ảnh poster đã up.
3. Kiểm tra hiển thị các trường tiêu đề, thời gian, địa điểm.

### Test Data

| Trường | Giá trị |
| --- | --- |
| Tiêu đề | Thắp sáng ước mơ |
| Thời gian | 21/03/2026 06:00 |
| Địa điểm | Pham Van Sang High school |

### Expected Result

1. Hệ thống tự động tạo sự kiện mới theo poster đã import bao gồm:
- Tên sự kiện được fill đúng
- Thời gian đúng
- Địa điểm đúng
- Các trường khác để trống nếu AI không nhận diện.

### Ghi chú / Giả định

- .

---

## TC_CE_004 — Hai người dùng chỉnh sửa cùng một Draft trên hai tab

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_004 |
| **Test Scenario** | Kiểm tra xung đột dữ liệu khi cùng chỉnh sửa một Draft trên hai tab. |
| **Loại** | Negative |
| **Mức ưu tiên** | High |
| **Preconditions** | Đã có một Draft Event. |

### Test Steps

1. Mở Draft trên Tab A.
2. Mở cùng Draft trên Tab B.
3. Tab A cập nhật Description và Save.
4. Tab B cập nhật Description khác và Save.

### Test Data

| Trường | Giá trị |
| --- | --- |
| Description A | Nội dung A |
| Description B | Nội dung B |

### Expected Result

1. Hệ thống phát hiện xung đột dữ liệu hoặc cảnh báo ghi đè.
2. Không mất dữ liệu mà không có thông báo.

### Ghi chú / Giả định

- Spec chưa mô tả cơ chế concurrent editing.

---

## TC_CE_005 — Suggest danh sách vị trí hiển thị theo tỉnh / thành phố đã chọn

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_005 |
| **Test Scenario** | Kiểm tra hiển thị danh sách vị trí theo tỉnh / thành phố đã chọn trước đó. |
| **Loại** | Positive |
| **Mức ưu tiên** | Medium |
| **Preconditions** | Đã chọn tỉnh / thành phố. |

### Test Steps

1. Truy cập chức năng **Tạo sự kiện** chọn **Tạo từ đầu**..
2. Nhập tiêu đề sự kiện, thời gian bắt đầu, kết thúc, tỉnh / thành phố.
3. Bấm nhập vị trí, nhập thông tin vị trí cần sử dụng.

### Test Data

| Trường | Giá trị |
| --- | --- |
| Tỉnh / thành phố | Hà Nội |
| Vị trí | Toà nhà Sông Đà, 125 Trần Phú, Văn Quán, Hà Đông, Hà Nội |

### Expected Result

1. Hệ thống chỉ hiển thị những địa điểm thuộc tỉnh / thành phố đã chọn.
2. Không hiển thị địa điểm của những thành phố khác thành phố đã chọn.

### Ghi chú / Giả định

- Giả định trường **Vị trí** phụ thuộc vào trường **Tỉnh / Thành phố**.
- Khi Tỉnh / Thành phố thay đổi, danh sách Vị trí phải được cập nhật tương ứng.
- Requirement hiện tại chưa mô tả rõ quy tắc này.

---

## TC_CE_006 — Rời trang khi chưa lưu

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_006 |
| **Test Scenario** | Thoát khỏi trang khi đã nhập dữ liệu nhưng chưa lưu. |
| **Loại** | Negative |
| **Mức ưu tiên** | Medium |
| **Preconditions** | Đã nhập các thông tin bắt buộc như: Tiêu đề, thời gian, địa điểm. |

### Test Steps

1. Truy cập chức năng **Tạo sự kiện** chọn **Tạo từ đầu**..
2. Nhập tiêu đề sự kiện, thời gian bắt đầu, kết thúc, tỉnh / thành phố.
3. Click menu khác hoặc đóng tab.

### Test Data

| Trường | Giá trị |
| --- | --- |
| Name | “Unsaved Event” |


### Expected Result

1. Hiển thị cảnh báo “Bạn có thay đổi chưa được lưu”; cho phép “Ở lại” hoặc “Rời đi”.

### Ghi chú / Giả định

- Requirement chưa mô tả hành vi khi người dùng rời khỏi trang trong lúc chưa lưu dữ liệu.
- Giả định hệ thống sẽ hiển thị cảnh báo khi phát hiện có thay đổi chưa được lưu (Unsaved Changes).
- Nếu đây không phải hành vi mong muốn, cần xác nhận với BA/PO.

---

## TC_CE_007 — Kiểm tra báo lỗi khi thêm thông tin vé

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_007 |
| **Test Scenario** | Kiểm tra hệ thống thông báo lỗi khi nhập thiếu thông tin tên loại vé. |
| **Loại** | Negative |
| **Mức ưu tiên** | Medium |
| **Preconditions** | Đang tạo sự kiện có sử dụng vé. |

### Test Steps

1. Truy cập chức năng **Tạo sự kiện** chọn **Tạo từ đầu**..
2. Nhập tiêu đề sự kiện, thời gian bắt đầu, kết thúc, tỉnh / thành phố.
3. Thêm loại vé, bỏ trống phần tên vé và nhập các thông tin khác như thời gian bán vé, giới hạn độ tuổi...
4. Nhấn 'Lưu'

### Test Data

| Trường | Giá trị |
| --- | --- |
| Tên vé | '' |
| Thời gian | 17/07/2026 06:00 - 17/07/2026 18:00 |
| Giới hạn độ tuổi | 4 |


### Expected Result

1. Không lưu được vé
2. Focus vào trường Tên vé, border màu đỏ và hiển thị message "Cần nhập tên vé".

### Ghi chú / Giả định

- Nên để thông báo lỗi hoặc cảnh báo ở chỗ dễ nhìn nhất để giúp người dùng dễ thao tác trên hệ thống.

---

## TC_CE_008 — Hiển thị vị trí theo keyword đã nhập

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_008 |
| **Test Scenario** | Kiểm tra hệ thống suggest vị trí theo keyword đã nhập. |
| **Loại** | Positive |
| **Mức ưu tiên** | Medium |
| **Preconditions** | Đang tạo sự kiện có sử dụng vé. |

### Test Steps

1. Truy cập chức năng **Tạo sự kiện** chọn **Tạo từ đầu**..
2. Nhập tiêu đề sự kiện, thời gian bắt đầu, kết thúc, tỉnh / thành phố.
3. Tại mục 'Nhập vị trí', nhập thông tin vị trí theo keyword
4. Nhấn 'Lưu'

### Test Data

| Trường | Giá trị |
| --- | --- |
| Vị trí | Võ Thị Sáu |



### Expected Result

1. Hiển thị danh sách những địa điểm có bao gồm ký tự 'Võ Thị Sáu'.

### Ghi chú / Giả định

- Cần hiển thị list danh sách suggest ra các địa điểm nhanh hơn.
- Trường hợp không tìm được địa chỉ theo keyword phải hiển thị thông báo 'Không tìm thấy dữ liệu phù hợp'.

---

## TC_CE_009 — Kiểm tra upload ảnh đúng định dạng

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_009 |
| **Test Scenario** | Kiểm tra upload ảnh lên hệ thống. |
| **Loại** | Positive |
| **Mức ưu tiên** | Medium |
| **Preconditions** | Đang tạo sự kiện có sử dụng vé. |

### Test Steps

1. Truy cập chức năng **Tạo sự kiện** chọn **Tạo từ đầu**..
2. Nhập tiêu đề sự kiện, thời gian bắt đầu, kết thúc, tỉnh / thành phố.
3. Thêm hình ảnh trên mục tiêu đề sự kiện, chọn ảnh JPG có trên máy.

### Test Data

| Trường | Giá trị |
| --- | --- |
| File | Images.JPG |
| Size | 48kb |


### Expected Result

1. Upload thành công, hiển thị preview ảnh.
2. Không hiện thông báo lỗi và có thể tiếp tục tạo sự kiện.

### Ghi chú / Giả định

- Giả định hệ thống hỗ trợ upload các định dạng JPG, PNG và WEBP.
- Giả định người dùng có quyền tạo sự kiện và upload poster.

---

## TC_CE_010 — Tạo sự kiện với cấu hình Vé có phí nhưng nhập giá tiền âm hoặc chữ cái

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_010 |
| **Test Scenario** | Đảm bảo trường nhập giá vé chỉ chấp nhận số nguyên dương lớn hơn hoặc bằng 0, không chấp nhận số âm hay ký tự đặc biệt/chữ cái.|
| **Loại** | Negative |
| **Mức ưu tiên** | Medium |
| **Preconditions** |   1. Tài khoản đã đăng nhập thành công và đang ở trang Tạo sự kiện.. |

### Test Steps

  1. Nhập đầy đủ các thông tin sự kiện hợp lệ.
  2. Ở phần "Thông tin Vé", chọn loại vé "Có phí".
  3. Nhập giá trị âm (ví dụ: `-50000`) vào ô "Giá vé".
  4. Nhấn nút "Tạo sự kiện" và quan sát phản hồi.
  5. Thay đổi giá vé thành ký tự chữ (ví dụ: `"abc"`) và quan sát.

### Test Data

| Trường | Giá trị |
| --- | --- |
| Giá vé 1 | -50000 |
| Giá vé 2 | abc |


### Expected Result

1. Hệ thống ngăn chặn nhập ký tự chữ vào ô giá vé (hoặc tự động xóa ký tự chữ).
2. Đối với giá vé âm, hệ thống báo lỗi: `"Giá vé phải lớn hơn hoặc bằng 0"`.
3. Không thể tạo sự kiện cho đến khi sửa giá vé hợp lệ.

### Ghi chú / Giả định

- Giả định hệ thống chỉ chp phép nhập tiền >= 0  và không nhận kỹ tự khác ngoài số.

---
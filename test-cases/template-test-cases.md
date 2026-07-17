# Test Cases — Chức năng tạo sự kiện

> Copy file này thành `test-cases-tao-su-kien.md` rồi điền. Xoá các dòng hướng dẫn (bắt đầu bằng `>`) khi nộp.

- **Ứng viên:** [Họ tên]
- **Chức năng:** Tạo sự kiện
- **URL:** https://staging.checkevent.vn/create-event
- **Tài liệu tham chiếu:** https://docs.checkevent.vn/vi/organizers/create-event
- **Ngày viết:** [dd/mm/yyyy]

## Bảng tổng hợp

> Bảng này giúp người đọc nắm nhanh phạm vi bài của bạn. Điền sau khi đã viết xong chi tiết bên dưới.

| ID | Test Scenario | Loại | Mức ưu tiên |
| --- | --- | --- | --- |
| TC_CE_000 | [Ví dụ minh hoạ — xoá dòng này khi nộp] | Positive | High |
| TC_CE_001 | | | |
| TC_CE_002 | | | |

---

## TC_CE_000 — [VÍ DỤ MINH HOẠ, XOÁ KHI NỘP]

> Đây là ví dụ về mức độ chi tiết chúng tôi mong đợi — đặc biệt ở phần Test Data và Expected Result. Nội dung dưới đây là giả định, không phải mô tả đúng hệ thống thật. Đừng chép lại; hãy viết test case của riêng bạn.

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_000 |
| **Test Scenario** | Không cho phép đặt thời gian kết thúc sớm hơn thời gian bắt đầu |
| **Loại** | Negative |
| **Mức ưu tiên** | High |
| **Preconditions** | 1. Người dùng đã đăng nhập bằng tài khoản có quyền tổ chức sự kiện<br>2. Đang ở màn hình `/create-event`<br>3. Các trường bắt buộc khác đã điền hợp lệ |

**Test Steps**

1. Nhập tên sự kiện hợp lệ vào trường "Tên sự kiện"
2. Chọn thời gian bắt đầu: `20/08/2026 14:00`
3. Chọn thời gian kết thúc: `20/08/2026 10:00`
4. Bấm nút "Tạo sự kiện"

**Test Data**

| Trường | Giá trị |
| --- | --- |
| Tên sự kiện | `Hội thảo kiểm thử phần mềm 2026` |
| Thời gian bắt đầu | `20/08/2026 14:00` |
| Thời gian kết thúc | `20/08/2026 10:00` |

**Expected Result**

1. Sự kiện **không** được tạo.
2. Hiển thị thông báo lỗi ngay tại trường thời gian kết thúc, nội dung chỉ rõ thời gian kết thúc phải sau thời gian bắt đầu.
3. Dữ liệu đã nhập ở các trường khác được giữ nguyên, người dùng không phải nhập lại.
4. Không có sự kiện mới nào xuất hiện trong danh sách sự kiện của tài khoản.

**Ghi chú / Giả định**

Tài liệu không nêu rõ hệ thống chặn ở phía client hay phía server. Test case này chỉ yêu cầu sự kiện không được tạo và người dùng nhận được thông báo rõ ràng, không ràng buộc cách hiện thực.

---

## TC_CE_001 — [Tiêu đề test case]

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_001 |
| **Test Scenario** | |
| **Loại** | Positive / Negative |
| **Mức ưu tiên** | High / Medium / Low |
| **Preconditions** | |

**Test Steps**

1.
2.
3.

**Test Data**

| Trường | Giá trị |
| --- | --- |
| | |

**Expected Result**

1.

**Ghi chú / Giả định**

---

## TC_CE_002 — [Tiêu đề test case]

| Trường | Nội dung |
| --- | --- |
| **Test Case ID** | TC_CE_002 |
| **Test Scenario** | |
| **Loại** | |
| **Mức ưu tiên** | |
| **Preconditions** | |

**Test Steps**

1.

**Test Data**

| Trường | Giá trị |
| --- | --- |
| | |

**Expected Result**

1.

**Ghi chú / Giả định**

---

> Copy khối trên cho các test case tiếp theo. Tổng cộng 5–10 test case.

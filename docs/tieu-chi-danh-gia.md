# Tiêu chí đánh giá

Chúng tôi công khai tiêu chí chấm để bạn biết nên đầu tư công sức vào đâu. Không có bẫy nào ở đây cả.

## Chúng tôi chấm gì

| Tiêu chí | Trọng số | Chúng tôi tìm gì |
| --- | --- | --- |
| **Độ bao phủ và chủ đích** | 30% | Test case có nhắm vào vùng rủi ro thật không, hay chỉ liệt kê cho đủ số? Có cả positive lẫn negative? Có nghĩ tới boundary, dữ liệu bất thường, luồng bị gián đoạn? |
| **Chất lượng viết test case** | 25% | Một người khác đọc vào có chạy lại được y hệt không? Test Data có cụ thể không, hay chỉ ghi "dữ liệu hợp lệ"? Expected Result có kiểm chứng được không? |
| **Tư duy phản biện về requirement** | 25% | Bạn có phát hiện điểm mơ hồ trong tài liệu không? Giả định có được ghi lại rõ ràng không? Đây là phần phân hoá ứng viên mạnh nhất. |
| **Chất lượng báo cáo bug** | 10% | Nếu có bug: các bước tái hiện có rõ không, có minh chứng không, đánh giá mức độ có hợp lý không. Không tìm ra bug nào không bị trừ điểm. |
| **Trình bày và tổ chức** | 10% | Repo có dễ đọc không, README có trả lời đúng 3 câu hỏi được yêu cầu không. |

## Những điều gây ấn tượng tốt

- Một test case cho thấy bạn hiểu **vì sao** chỗ đó dễ hỏng, chứ không chỉ **cái gì** cần bấm.
- Ghi lại một giả định kèm lý do, thay vì im lặng chọn bừa một cách hiểu.
- Nêu rõ giới hạn của bài làm: "Tôi chưa kiểm thử phần X vì thiếu quyền truy cập Y."
- Biết ưu tiên: nói được test case nào quan trọng nhất và vì sao.

## Những điều làm giảm điểm

- Test case chung chung tới mức không tái hiện được ("Nhập thông tin và kiểm tra kết quả").
- 10 test case gần như trùng nhau, chỉ khác một trường dữ liệu.
- Expected Result mơ hồ kiểu "Hệ thống hoạt động đúng".
- README bỏ trống phần giả định — với chúng tôi đây là phần quan trọng nhất của bài.

## Những điều **không** ảnh hưởng tới kết quả

- Bạn chọn Markdown, CSV hay Excel.
- Bạn dùng đúng cấu trúc thư mục template hay tự tổ chức lại.
- Bạn có tìm ra bug hay không (staging có thể đang chạy rất ổn).
- Số lượng test case, miễn nằm trong khoảng 5–10.
- Lỗi chính tả lặt vặt.

## Sau khi nộp

Chúng tôi phản hồi trong vòng **3 ngày làm việc**. Nếu bạn đi tiếp, vòng phỏng vấn sẽ dành phần lớn thời gian trao đổi quanh chính bài làm này — nên hãy viết những gì bạn thật sự bảo vệ được.

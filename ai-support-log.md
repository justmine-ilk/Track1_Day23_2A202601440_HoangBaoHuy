# AI Support Log

## AI đã giúp tôi ở đâu?

AI đã giúp tôi chuyển brief Day 23 thành một chuỗi câu hỏi phản biện: core action nào gần core value, hành vi đó xuất hiện theo nhịp nào, metric nào đo được value, retention cần đủ sáu thành phần, và event nào có thể dùng để kiểm chứng. AI cũng gợi ý các ứng viên cho core action, cấu trúc Metrics Pack HTML, tên event dạng `object_action` và acceptance criteria chống bắn event trùng.

Trong phiên này, AI hỏi để tôi tự xác nhận phạm vi: khách du lịch tự túc, use case tạo lịch trình khả thi, core action là lưu lịch trình khả thi, cadence là theo từng chuyến/project-based, và cửa sổ retention vận hành là 90 ngày.

## AI sai, hời hợt hoặc đề xuất metric sai nature ở đâu?

Chưa có đề xuất nào bị tôi kết luận là hoàn toàn sai, nhưng các mốc 7 ngày cho activation và 90 ngày cho retention chỉ là giả định vận hành, không phải dữ liệu người dùng hay benchmark ngành. Nếu coi các mốc này là sự thật thì sẽ dễ ép hành vi du lịch theo daily/weekly hoặc báo cáo một con số retention thiếu cơ sở.

Ngoài ra, “lưu lịch trình” và “dùng lại lịch trình” không được đánh đồng: lưu là completion rule của core action; dùng lại là bằng chứng bổ sung về value và có thể là leading/engagement signal. Vì vậy retention được định nghĩa bằng việc lưu một itinerary khả thi cho chuyến khác, không phải chỉ mở lại cùng một itinerary.

## Tôi đã tự sửa hoặc quyết định lại điều gì?

- Tôi xác nhận persona là khách du lịch tự túc và chỉ phân tích một use case chính.
- Tôi chọn **lưu lịch trình khả thi** thay vì mở app, đăng nhập, hỏi AI hoặc chỉ xem output.
- Tôi chọn cadence **theo từng chuyến/project-based** vì nhu cầu lập kế hoạch xuất hiện khi có chuyến đi, không tự nhiên lặp mỗi ngày.
- Tôi chọn cửa sổ retention 90 ngày làm giả định đầu tiên và ghi rõ cần hiệu chỉnh bằng dữ liệu thật.
- Tôi giữ nguyên nguyên tắc không thêm benchmark giả và chỉ giữ event có thể map về metric.



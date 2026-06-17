Đáp án: Phương án B
Phân tích lý do lựa chọn

Phương án B thể hiện đúng trách nhiệm của người học và vai trò "kiểm duyệt viên" (Verifier) khi sử dụng AI trong lập trình.

Mặc dù AI có thể sinh ra đoạn mã hoạt động đúng với một số bộ kiểm thử đơn giản, người học vẫn phải chịu trách nhiệm kiểm tra tính đúng đắn của giải pháp trong bối cảnh thực tế. Đối với các bài toán tài chính, việc sử dụng double hoặc float có thể gây sai số do cách biểu diễn số thực trong hệ nhị phân. Những sai số nhỏ này có thể tích lũy qua nhiều lần tính lãi và dẫn đến kết quả không chính xác.

Vì vậy, người học cần:

Nhận diện rủi ro kỹ thuật của lời giải do AI đề xuất.
Tra cứu tài liệu chính thức của Java để xác minh phương pháp phù hợp.
Sử dụng BigDecimal và RoundingMode theo thông lệ chuẩn trong các ứng dụng tài chính.
Thiết kế lại prompt để AI tạo ra lời giải tốt hơn.
Tự kiểm thử với các trường hợp biên như:
Số tiền rất lớn.
Lãi suất rất nhỏ.
Thời gian gửi dài.

Đây chính là tinh thần của liêm chính học thuật: sử dụng AI như công cụ hỗ trợ, không xem AI là nguồn chân lý tuyệt đối.

Nhược điểm của Phương án A

Phương án A không phù hợp.

Các vấn đề:

Tin tưởng hoàn toàn vào đầu ra của AI mà không kiểm chứng.
Chỉ dựa vào việc "test pass" trên bộ dữ liệu đơn giản.
Không đánh giá tính đúng đắn trong bối cảnh nghiệp vụ thực tế.
Vi phạm tinh thần học thuật vì không thực hiện bước xác minh độc lập.

Một chương trình có thể vượt qua bài kiểm thử của lớp học nhưng vẫn không đạt tiêu chuẩn kỹ thuật trong môi trường thực tế.

Nhược điểm của Phương án C

Phương án C còn kém hơn A.

Lý do:

float có độ chính xác thấp hơn double.
Việc đổi từ double sang float không giải quyết vấn đề sai số mà còn làm sai số lớn hơn.
Không có bất kỳ hoạt động kiểm chứng hoặc tra cứu tài liệu nào.
Quyết định kỹ thuật được đưa ra dựa trên suy đoán thay vì bằng chứng.

Trong các ứng dụng tài chính, float gần như không được khuyến nghị sử dụng cho các phép tính tiền tệ chính xác.
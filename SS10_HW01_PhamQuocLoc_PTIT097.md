# BÀI 1: PHÂN TÍCH & LỰA CHỌN CHIẾN LƯỢC TÀI LIỆU HÓA

## Đáp án lựa chọn

**Em chọn phương án B.**

---

## Lý do lựa chọn

Theo em, phương án B là phù hợp nhất vì Antigravity có thể đọc và lập chỉ mục (index) toàn bộ source code của dự án trước khi phân tích. Nhờ đó AI không chỉ đọc từng file riêng lẻ mà còn hiểu được mối liên kết giữa các lớp như Controller, Service, Repository và JWT Security Filter.

Khi yêu cầu AI đóng vai trò là **System Analyst**, AI sẽ tập trung phân tích luồng xử lý nghiệp vụ thay vì chỉ giải thích từng đoạn mã Java. Điều này phù hợp với yêu cầu của đề bài là xây dựng tài liệu SRS.

Ngoài ra, prompt đã chỉ rõ đầu ra cần có:

- Pre-conditions
- Main Flow
- Exceptions

nên AI sẽ tạo tài liệu theo đúng cấu trúc mong muốn thay vì chỉ mô tả code.

Đây cũng là cách làm đúng với nội dung đã học trong Session 10, khi sử dụng AI để phân tích toàn bộ dự án thay vì từng file riêng.

---

## Lý do không chọn phương án A

Ở phương án A, GitHub Copilot chỉ giải thích từng file hoặc từng đoạn code được chọn.

Điều này vẫn hỗ trợ đọc hiểu mã nguồn nhưng người dùng phải tự ghép các thông tin lại để viết tài liệu.

Nếu luồng xử lý đi qua nhiều lớp thì rất dễ bỏ sót một bước hoặc hiểu chưa đầy đủ nghiệp vụ.

---

## Lý do không chọn phương án C

Phương án C yêu cầu sao chép nhiều file rồi dán vào ChatGPT hoặc Gemini.

Cách này có một số hạn chế:

- Mất thời gian khi phải copy thủ công.
- Dễ quên một file liên quan.
- Nếu project lớn thì có thể vượt giới hạn số lượng ký tự của prompt.
- AI chỉ phân tích những gì được cung cấp nên nếu thiếu file sẽ dễ hiểu sai luồng xử lý.

---

## Kết luận

Em chọn **phương án B** vì đây là cách tiếp cận phù hợp nhất để phân tích một dự án có nhiều lớp liên kết với nhau.

Việc index toàn bộ source code giúp AI hiểu đầy đủ luồng xử lý và tạo tài liệu SRS chính xác hơn, đồng thời giảm nguy cơ thiếu ngữ cảnh so với hai phương án còn lại.

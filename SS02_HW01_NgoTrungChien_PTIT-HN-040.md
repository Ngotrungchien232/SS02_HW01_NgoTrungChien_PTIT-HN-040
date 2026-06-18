# BÀI 1: Phân tích & Lựa chọn Công cụ Tối ưu

## Đáp án lựa chọn

**Phương án C**

---

## Phân tích tại sao phương án C là tối ưu nhất

Phương án C tận dụng đúng thế mạnh của từng loại công cụ và giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching), từ đó nâng cao năng suất làm việc.

### 1. Viết tài liệu API Guide bằng Web Chat

Web Chat có khả năng xử lý ngôn ngữ tự nhiên và tạo nội dung văn bản rất tốt. Việc sử dụng ChatGPT hoặc Claude để phác thảo tài liệu Markdown giúp tiết kiệm thời gian và tạo ra tài liệu rõ ràng, dễ đọc.

### 2. Refactor lớp Book bằng Agentic/Repository-wide Assistant

Tác vụ này liên quan đến nhiều tệp tin phụ thuộc lẫn nhau:

- Book.java
- BookService.java
- BookController.java
- BookRepository.java

Trợ lý lập trình cấp cao có thể phân tích toàn bộ dự án, hiểu mối liên hệ giữa các tệp và cập nhật đồng bộ các thay đổi. Điều này giúp giảm nguy cơ bỏ sót tệp hoặc tạo lỗi không nhất quán.

### 3. Sửa lỗi cú pháp bằng Inline Assistant

Các lỗi nhỏ như:

- Thiếu dấu chấm phẩy (;)
- Sai kiểu dữ liệu
- Lỗi cú pháp đơn giản

không cần phân tích toàn bộ dự án. Trợ lý lập trình ngay trong IDE có thể sửa nhanh tại chỗ, giúp lập trình viên không phải rời khỏi môi trường làm việc.

### Lợi ích về quản lý ngữ cảnh

- Mỗi công cụ được sử dụng đúng phạm vi ngữ cảnh mà nó xử lý tốt nhất.
- Giảm việc sao chép dữ liệu giữa IDE và Web Chat.
- Hạn chế mất tập trung do chuyển đổi qua lại giữa nhiều môi trường.
- Tăng tốc độ hoàn thành công việc và giảm sai sót.

---

## Nhược điểm của phương án A

### Sử dụng Web Chat cho cả 3 tác vụ

Nhược điểm:

- Phải liên tục sao chép mã nguồn từ IDE sang Web Chat và ngược lại.
- Gây ra nhiều lần chuyển đổi ngữ cảnh (Context Switching).
- Dễ bỏ sót thông tin khi dự án có nhiều tệp.
- Context Window của Web Chat có giới hạn nên có thể không nắm được toàn bộ cấu trúc dự án lớn.
- Tốn thời gian thao tác thủ công.

=> Hiệu quả thấp và dễ phát sinh lỗi khi refactor nhiều tệp.

---

## Nhược điểm của phương án B

### Sử dụng Inline Code Assistant cho cả 3 tác vụ

Nhược điểm:

- Phù hợp với sửa lỗi nhanh và gợi ý mã nguồn.
- Không mạnh trong việc tạo tài liệu dài và mô tả nghiệp vụ.
- Khả năng hiểu toàn bộ dự án thường hạn chế hơn Agentic Assistant.
- Khó thực hiện các thay đổi đồng bộ trên nhiều tệp phức tạp.

=> Hiệu quả cho các tác vụ nhỏ nhưng chưa tối ưu cho viết tài liệu và refactor toàn dự án.

---

## Kết luận

Phương án C là lựa chọn tối ưu nhất vì sử dụng đúng công cụ cho đúng nhiệm vụ. Cách tiếp cận này tận dụng tốt phạm vi ngữ cảnh của từng công cụ, giảm Context Switching, tăng năng suất lập trình và hạn chế lỗi phát sinh trong quá trình phát triển dự án.

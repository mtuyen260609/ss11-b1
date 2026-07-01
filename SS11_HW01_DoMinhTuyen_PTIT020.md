# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Phương án được chọn

**Chọn: Phương án B**

> "Đóng vai Senior Java Developer. Nhiệm vụ: Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng. Ngữ cảnh: Hệ thống E-commerce, cần validate trước khi gửi API thanh toán. Ràng buộc: Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái. Định dạng: Chỉ trả về mã nguồn Java trong một code block, không giải thích."

---

# Lý do lựa chọn

Phương án B là lựa chọn tối ưu vì prompt được xây dựng đầy đủ theo **cấu trúc 5 thành phần** của một prompt chất lượng:

## 1. Vai trò (Role)

- Chỉ định AI đóng vai **Senior Java Developer**.
- Giúp AI tạo mã nguồn theo tư duy của lập trình viên có kinh nghiệm.
- Tăng khả năng sinh code đúng chuẩn và dễ bảo trì.

## 2. Mục tiêu (Objective)

- Xác định rõ nhiệm vụ là viết class `PaymentValidator`.
- Chức năng cụ thể là kiểm tra số thẻ tín dụng bằng thuật toán **Luhn**.
- AI không bị hiểu sai sang các chức năng khác.

## 3. Ngữ cảnh (Context)

- Nêu rõ hệ thống thuộc lĩnh vực **E-commerce**.
- Việc kiểm tra được thực hiện trước khi gọi API thanh toán.
- AI hiểu được mục đích sử dụng của đoạn mã trong dự án.

## 4. Ràng buộc (Constraints)

Prompt quy định rõ:

- Sử dụng **Java 17**.
- Bắt buộc triển khai thuật toán **Luhn**.
- Ném `IllegalArgumentException` nếu:
    - Thẻ rỗng.
    - Thẻ chứa ký tự chữ cái.

Các ràng buộc này giúp mã nguồn đáp ứng đúng yêu cầu kỹ thuật của dự án.

## 5. Định dạng (Format)

- Chỉ trả về mã nguồn Java.
- Đặt trong một code block.
- Không giải thích thêm.

Điều này giúp kết quả dễ dàng sao chép trực tiếp vào dự án mà không cần chỉnh sửa.

---

# Phân tích phương án A

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

## Nhược điểm

- Không chỉ định vai trò của AI.
- Không có ngữ cảnh của dự án.
- Không quy định phiên bản Java.
- Không yêu cầu xử lý ngoại lệ.
- Không quy định định dạng đầu ra.

## Rủi ro

- AI có thể sinh mã quá đơn giản.
- Có thể bỏ qua kiểm tra dữ liệu đầu vào.
- Có thể không ném ngoại lệ khi dữ liệu không hợp lệ.
- Mã nguồn có thể không phù hợp với tiêu chuẩn của dự án.

---

# Phân tích phương án C

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

## Nhược điểm

- Prompt chứa quá nhiều yêu cầu không liên quan đến nhiệm vụ chính.
- Trộn nhiều mục tiêu:
    - Viết code Java.
    - Thiết kế cơ sở dữ liệu.
    - Hướng dẫn cài đặt.
    - Kết nối JDBC.

## Rủi ro

- AI dễ bị lệch trọng tâm và tạo ra nội dung không cần thiết.
- Làm tăng nguy cơ **hallucination** khi tự đề xuất cấu trúc database hoặc cách triển khai không đúng với dự án.
- Kết quả dài, khó sử dụng và không đáp ứng đúng mục tiêu ban đầu là xây dựng lớp `PaymentValidator`.

---

# Kết luận

Phương án **B** là lựa chọn tối ưu vì đáp ứng đầy đủ cấu trúc **5 thành phần của Prompt** gồm **Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng**. Nhờ đó AI hiểu rõ yêu cầu, sinh mã nguồn chính xác, đúng chuẩn dự án và giảm đáng kể nguy cơ sai lệch ngữ cảnh hoặc tạo ra nội dung không cần thiết so với hai phương án còn lại.
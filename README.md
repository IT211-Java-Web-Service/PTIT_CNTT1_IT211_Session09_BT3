# Phân tích Lombok và Parameterized Logging

- `@Slf4j` tự động tạo logger đúng theo class hiện tại, giúp loại bỏ đoạn khai báo logger thủ công và tránh lỗi copy-paste sai nguồn log.
- Khi dùng toán tử `+`, Java phải nối chuỗi và chuyển đổi biến thành chuỗi trước khi gọi phương thức log, kể cả khi mức log tương ứng đang bị tắt.
- Với placeholder `{}`, SLF4J chỉ định dạng thông điệp khi mức log được bật. Vì vậy chương trình tránh được các thao tác tạo chuỗi không cần thiết và giảm chi phí CPU.

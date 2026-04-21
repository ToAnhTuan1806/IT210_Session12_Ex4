Phần 1 – Phân tích

Spring Boot quản lý các cấu hình mặc định thông qua cơ chế Auto-configuration kết hợp với hệ thống Default Properties.
Khi ứng dụng khởi động, Spring Boot sẽ tự động cấu hình các thành phần dựa trên dependency có trong project.
Các giá trị mặc định (ví dụ: port = 8080) đã được định nghĩa sẵn bên trong framework.

Chúng ta có thể xem danh sách các cấu hình tại:
   File tài liệu chính thức của Spring Boot (Application Properties)
   Trong source code của Spring Boot (các class cấu hình)
   Hoặc IntelliJ gợi ý khi gõ trong application.properties
Ý nghĩa
   Không cần cấu hình vẫn chạy được (convention over configuration)
   Có thể override dễ dàng bằng application.properties
   Giúp giảm thời gian setup và tránh lỗi cấu hình
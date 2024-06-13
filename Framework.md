# 1.Giới thiệu CodeIgniter:
 ## 1. Ưu điểm:

* Dễ học và triển khai: CodeIgniter có một cấu trúc mạnh mẽ và dễ hiểu, cho phép người dùng nhanh chóng bắt đầu phát triển ứng dụng mà không cần có kiến thức sâu về framework.

* Tốc độ cao: Với cấu trúc gọn nhẹ và ít yêu cầu, CodeIgniter thường có hiệu suất cao trong việc xử lý các yêu cầu web.

* Tài liệu phong phú: CodeIgniter có một cộng đồng lớn và nhiều tài liệu hỗ trợ, bao gồm hướng dẫn, ví dụ và diễn đàn để giúp người dùng giải quyết vấn đề và học hỏi.

* Bảo mật tốt: CodeIgniter cung cấp nhiều tính năng bảo mật tích hợp sẵn như bảo vệ chống tấn công SQL injection, XSS (Cross-site Scripting), và CSRF (Cross-site Request Forgery).

* Tích hợp dễ dàng: CodeIgniter có khả năng tích hợp tốt với nhiều thư viện và plugin bên thứ ba, giúp mở rộng chức năng của ứng dụng một cách dễ dàng.
## 2. Nhược điểm:

* Hạn chế trong quản lý dependencies: CodeIgniter không cung cấp một hệ thống quản lý dependencies như Composer, điều này có thể làm cho việc quản lý các gói phụ thuộc trở nên khó khăn hơn so với các framework khác.

* Không đảm bảo sự linh hoạt lớn: CodeIgniter không cung cấp các tính năng như Dependency Injection (DI) và Inversion of Control (IoC) một cách tự nhiên như các framework khác, điều này có thể làm giảm sự linh hoạt trong việc phát triển ứng dụng.

* Thiếu các tính năng tiên tiến: So với một số framework PHP hiện đại khác, CodeIgniter thiếu một số tính năng tiên tiến như ORM (Object-Relational Mapping) tích hợp sẵn hoặc hệ thống template engine mạnh mẽ.

* Quy mô dự án lớn: CodeIgniter thích hợp cho các dự án nhỏ đến trung bình, nhưng có thể gặp khó khăn trong việc quản lý và phát triển các ứng dụng lớn và phức tạp hơn.

* Hạn chế về tài nguyên: CodeIgniter có thể không phù hợp cho các dự án đòi hỏi tính năng và hiệu suất cao hơn, do không có sự hỗ trợ tốt cho các tính năng nâng cao và khả năng mở rộng tốt như các framework khác. 
# 2.Cài đặt CodeIgniter:

* Tải xuống phiên bản mới nhất của CodeIgniter từ trang chính thức: https://github.com/codeigniter4/userguide/releases .
* Giải nén tập tin và lưu vào thư mục dự án của bạn.

# 3.Cấu hình CodeIgniter:

* Chỉnh sửa file cấu hình application/config/config.php để đảm bảo cài đặt base URL chính xác cho ứng dụng của bạn.
* Cấu hình cơ sở dữ liệu bằng cách chỉnh sửa file application/config/Database.php.

# 4.Tạo Controller, Model, và View:

* Tạo một Controller(LoginController.php) mới trong thư mục application/controllers để xử lý logic của trang "LoginView.php".
* Tạo một Model(LoginModel.php) trong thư mục application/models để tương tác với cơ sở dữ liệu .
* Tạo một View(LoginView.php) trong thư mục application/views để hiển thị nội dung trang "LoginView.php".

# 5.Cấu hình Route:

* Cấu hình các route trong file application/config/routes.php để ánh xạ các URL vào các phương thức của Controller tương ứng.
* Đảm bảo rằng route cho trang "LoginView.php" được cấu hình đúng để hiển thị nội dung của trang này.

# 6.Chạy code:
* Mở terminal và gõ câu lệnh: php spark serve
* Mở link localhost được hiển thị của bạn VD : http://localhost:8080
# 7. Giao diện chạy code:
![image](https://github.com/Hung06/BTL-WNC/assets/96820031/5023b1f4-42a5-4e6c-a1ec-c8cde2d47b53)

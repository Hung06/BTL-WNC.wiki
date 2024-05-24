
# 1.Cài đặt CodeIgniter:

* Tải xuống phiên bản mới nhất của CodeIgniter từ trang chính thức: https://github.com/codeigniter4/userguide/releases .
* Giải nén tập tin và lưu vào thư mục dự án của bạn.

# 2.Cấu hình CodeIgniter:

* Chỉnh sửa file cấu hình application/config/config.php để đảm bảo cài đặt base URL chính xác cho ứng dụng của bạn.
* Cấu hình cơ sở dữ liệu bằng cách chỉnh sửa file application/config/Database.php.

# 3.Tạo Controller, Model, và View:

* Tạo một Controller mới trong thư mục application/controllers để xử lý logic của trang "HelloWorld".
* Tạo một Model trong thư mục application/models để tương tác với cơ sở dữ liệu nếu cần.
* Tạo một View trong thư mục application/views để hiển thị nội dung trang "HelloWorld".

# 4.Cấu hình Route:

* Cấu hình các route trong file application/config/routes.php để ánh xạ các URL vào các phương thức của Controller tương ứng.
* Đảm bảo rằng route cho trang "HelloWorld" được cấu hình đúng để hiển thị nội dung của trang này.

# 5.Chạy code:
* Mở terminal và gõ câu lệnh: php spark serve
* Mở link localhost được hiển thị của bạn VD : http://localhost:8080
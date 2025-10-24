Hệ thống bao gồm nhiều dịch vụ nhỏ (services) hoạt động độc lập, giao tiếp với nhau thông qua API Gateway và message broker (RabbitMQ).
Các dịch vụ chính:

Auth Service – xử lý đăng ký, đăng nhập, xác thực người dùng.
Product Service – quản lý danh mục, thêm/sửa/xóa sản phẩm.
Order Service – xử lý đặt hàng, lưu trữ đơn hàng của người dùng.
API Gateway – định tuyến request đến đúng service.
RabbitMQ – dùng để truyền thông tin bất đồng bộ giữa các service.
Test all business logic with POSTMAN
Đăng ký người dùng
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/fe7fd3da-3e38-4e15-a911-63b57f5b0065" />
Đăng nhập người dùng
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/dd38adc0-7c5b-4e2d-8ed0-054398a337ea" />
Product Service
Thêm sản phẩm
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/fa3e96f0-72f3-474a-8832-ca404f4dce11" />
Order Service
Đặt hàng sản phẩm
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/12b34921-90f0-484a-a2bc-71458dbf10a2" />

Công nghệ sử dụng
Node.js / Express.js
MongoDB
RabbitMQ
Docker
JWT Authentication
RESTful API


Tác giả: Nguyễn Hải Quân
Mssv: 22678661


## Định nghĩa
- Backend Solution là tổng hợp các giải pháp công nghệ để xây dựng nên hệ thống back-end cho các dự án của EasyWeb. Hệ thống này cung cấp Restful API services cho phần Front-end sử dụng, như Single Page Application. 

## Mục Tiêu
- Backend Solution cho phép kế thừa, tích hợp những modules tính năng thành hệ thống hoàn chỉnh.
- Cho phép mở rộng, kết nối với các hệ thống khác trong tương lai nhưng không ảnh hưởng tới Front-end bên trên

## Yêu Cầu
1. Tách biệt Modules Authentication & Authorization, hoạt động độc lập và dễ dàng mở rộng, tích hợp các hệ thống khác trong tương lai
- Phân chia tính năng theo Modules và có thể hoạt động độc lập
- Dễ dàng mở rộng, triển khai thêm modules mới mà không ảnh hưởng tới hệ thống hiện tại
- Ưu tiên triển khai trên môi trường Linux để tối ưu chi phí vận hành

## Công nghệ
### Hiện tại
- Asp.net MVC 5, Web API 2, Identity 2
- Entity Framework 6
- DB: MSSQL Server 2012

### Sắp tới 
1. Modules tính năng theo dạng Restful API và áp dụng mô hình Micro Services, cho yêu cầu 2. 3.
  - Restful API cho phép kết hợp dễ dàng với Front-end Framework
  - Sử dụng SwaggerUI để tạo ra API document dễ dàng
  - Ưu điểm của mô hình Micro Services cho phát triển, mở rộng hệ thống cũng như vận hành

1. IdentityServer 4 (hoặc 3) cho yêu cầu 1. và 4.
  - Tích hợp tốt với Asp.net framework
  - hoạt động tốt với mô hình Micro Services
  - phân quyền cả cho Web, Softwares hoặc Mobile Apps

1. Asp.net Core, EntityFramework Core cho yêu cầu 4.
  - nhanh chóng, nhẹ nhàng khi lập  trình, không cần cài đặt nhiều
  - sử dụng Build Servers để đơn giản hoá khi phát triển, dễ dàng trong review, testing

1. Couchbase (NoSQL), Couchbase Mobile database
  - Đơn giản hoá cấu trúc ứng dụng nếu áp dụng tinh thần NoSQL vào lập trình, cũng như lưu trữ trong DB
  - Đơn giản việc write, query dữ liệu nhưng vẫn quen thuộc với RMDS db cũ, sử dụng `N1QL` 
  - Tốc độ cao với tính năng Memcached của DB, cho phép high traffic, low latency
  - Local first DB 

1. Git với github, gitlab, push to deploy
  - đề cao hoạt động TeamWork: quy trình trao đổi, quản lý công việc 
  - đơn giản, tự động trong việc triển khai, dễ dàng với từng Developers
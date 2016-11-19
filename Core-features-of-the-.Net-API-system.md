> Hầu hết các hệ thống back-end đều cần có tính năng quản lý người dùng với khả năng phân quyền linh hoạt, kiểm soát theo từng hành động. Ngoài ra, việc hỗ trợ truy cập thông qua API để đáp ứng hoạt động với đa thiết bị, đa môi trường client nhưng vẫn phải bảo đảm tính bảo mật, an toàn dữ liệu là yêu cầu cần phải có của một hệ thống chuẩn.

### Yêu cầu cần đáp ứng
- Module quản lý users
 - giao diện trực quan quản lý theo users, roles, groups
 - giao diện phân quyền theo actions 
 - Mở rộng thông tin users dễ dàng, phần thông tin này nên ở 1 Restful API riêng biệt
- Chức năng đăng nhập, đăng ký  
  - hoạt động được với web server, browser client, software client, mobile apps
  - single sign-on cho nhiều hệ thống
  - Qua external providers như FB, Gmail, Github,...
  - không bị ảnh hưởng khi bổ sung thêm thông tin cho users
  - cho phép các API khác sử dụng để verify access token

- Log & benchmark services
  - Cho phép Log theo Error, Info, warning và dễ dàng bật tắt các chế độ này, trong web.config
  - exception log
  - ví dụ mẫu benchmark tốc độ xử lý
- Restful API chuẩn
  - Vài ví dụ mẫu cho việc xây dựng restful API

 


## Mục đích (draft)
- Kiến trúc chuẩn để kế thừa, phát huy, là thế mạnh của team EasyWeb
- Xây dựng, phát triển đội ngũ nhân sự chuyên môn hoá theo từng phần của kiến trúc này 
- Tiêu chuẩn để chuyển đổi, cấu trúc các hệ thống đang có của khách hàng

## Yêu cầu (draft)
1. Phần giao diện có thể hoạt động độc lập và là Prototype với khách hàng
- Cho phép thực hiện từng phần nhưng vẫn dễ dàng kết nối
- Đặc tả do BA thực hiện, cũng là cơ sở tham chiếu cho nhiều bộ phận khác

## Hệ thống chia thành 3 phần cơ bản
> quản lý source code, build bằng git (github | gitlab)

> các phần này phải hỗ trợ push to deploy

### Microservices Back-end 
> Restful API, json input, output, SwaggerUI
>> Framework: Asp.net Core, Web API 2, MVC 5
>> EntityFramework (Core)
>> DB: Couchbase (NoSQL) | MSSQL

- Ưu tiên Asp.net Core, hoạt động đa nền tảng
- Ưu tiên IdentityServer, tách Authentication & Authorization
- Ưu tiên cấu trúc xử lý theo đối tượng (Object | Document DB) từ back-end code tới DB
- Push to Deploy và Server Auto-built

### Web front-end
> Ưu tiên mô hình mvcjs
>> Web Front (rivetJS, VueJS), Web Admin (Aurelia)

- tổng hợp component hay sử dụng trong các AdminCP themes
- mô hình quản lý modules chia theo thư mục
- dễ dàng cài đặt trên local, 
- cấu trúc layout giữ nguyên, dữ liệu binding

### HTML, CSS
> lập trình CSS sử dụng Sass, Less





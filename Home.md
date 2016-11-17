# EasyWeb Overview

### EasyBuider: a cross-platform sofware on Windows, Linux, Mac

### API EasyWeb `api.easywebhub.com`
> Cung cấp microservices API cho EasyBuilder and AdminCenter

- VPS: 107.175.56.236   win 2012 4GB RAM  US location  
- Couchbase VPS:  104.168.94.152 Ubuntu 14: 8GB RAM US (fair)

### AdminCenter EasyWeb `easyadmincp.com`
- US location 107.175.56.236 win 2012 4GB RAM
- same with `api.easywebhub.com`

### Source, Build Servers: `source.easywebhub.com`
> Chứa toàn bộ source dùng để build EasyWeb websites
> Chứa static websites, trong trường hợp đã build ở EasyBuilder tại máy users, hoặc ở Build Servers

- Git servers using Gogs open source
- Paris: Gogs Ubuntu 14: ARM 2G RAM, 50SSD, 212.47.253.180
- Source servers cần có SSD (HDD) lớn và mở rộng dễ dàng. CPU ko cần nhiều

### Deployment Servers

> Chỉ chứa static websites, cho 2 version `Demo` và `Production` 

- Singapore: Centos 7 x64: 1GB RAM: 45.76.150.222 
- Chứa luôn chứa năng 
   -  `Deployed Script`, Source [gitlab-vta](http://gitlab.vienthonga.com/nhudinhquocphuong/git-hook-listener)
   - Gogs Wrapper

- Trường hợp miễn phí, sẽ tiếp tục deploy lên github, surge.sh
- Trường hợp có phí sẽ sử dụng làm hosting website

### Build Servers
> Dùng để build source thành static websites

- Cần CPU nhiều, hoặc chia thành nhiều node để rút ngắn thời gian build

### Sơ đồ chung
- [System Overview](https://raw.githubusercontent.com/easywebhub/easyapp/semantic-ui/documents/System-Overview.png)
- [EasyWeb Components](https://github.com/easywebhub/easyapp/blob/semantic-ui/documents/EasyWeb%20Components.png?raw=true)
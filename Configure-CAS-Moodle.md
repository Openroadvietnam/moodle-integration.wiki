# Hướng dẫn thiết lập CAS và LDAP trên MOODLE

###  Bước 1: Đăng nhập vào tài khoản quản trị

Vào menu: Quản trị hệ thống ► Module  ► Chứng thực  ► Quản lí chứng thực

Kích hoạt plugin: CAS server (SSO)

![](http://www.moodlevn.esy.es/wp-content/uploads/2015/02/cas-moodle-0.png)

<center>Hình 1. Quản lý chứng thực trong MOODLE</center>

### Bước 2: Vào khối “Quản trị hệ thống” hoặc “Thiết lập”, chọn “Module” -> “Chứng thực” -> “Quản lý chứng thực”

![](http://www.moodlevn.esy.es/wp-content/uploads/2015/02/cas-moodle-1.png)

<center>Hình 2. Mở chế độ xác thực bằng CAS trong MOODLE</center>
### Bước 3: Mở chế độ xác thực bằng CAS bằng cách nháy đúp vào hình ![](http://www.moodlevn.esy.es/wp-content/uploads/2015/02/Capture.png) trong dòng “CAS server (SSO)”.
### Bước 4: Chọn “Thiết lập” để cấu hình máy chủ CAS.

![](http://www.moodlevn.esy.es/wp-content/uploads/2015/02/cas-moodle.png)

<center>Hình 3. Cấu hình máy chủ CAS</center>
### Bước 5: Điền các thông tin cần thiết:

+ Tên máy chủ: Địa chỉ của máy chủ

+ Base URI: bỏ trống nếu không có URI. Ví dụ nếu máy chủ CAS có host URL dạng host.domain.fr/CAS/ thì cas_baseuri= CAS/

+ Cổng kết nối: Thông thường là 8080 hoặc 8443

+ Phiên bản giao thức CAS: Phiên bản giao thức CAS đã dùng.

+ Thiết lập đăng xuất từ CAS: Chọn “Có” để cho phép người dùng đăng xuất khỏi MOODLE khi đang đăng nhập bằng tài khoản CAS.

+ Sử dụng nhiều phương thức xác thực: Chọn “Có” để cho phép người dùng đăng nhập vào MOODLE bằng cách sử dụng nhiều phương thức xác thực khác nhau.

![](http://www.moodlevn.esy.es/wp-content/uploads/2015/02/ldap-moodle.png)

<center>Hình 4. Thiết lập máy chủ LDAP</center>

### Bước 6: Thiết lập máy chủ LDAP: Điền cac thông tin thiết lập :

+ Địa chỉ URL của máy chủ

+ Chọn phiên bản LDAP

+ Sử dụng TLS (mặc định là “Không”)

+ Mã hóa LDAP: thông thường là utf-8

+ Kích thước trang: Mặc định là 250

![](http://www.moodlevn.esy.es/wp-content/uploads/2015/02/ldap-moodle-2.png)

<center>Hình 5. Thiết lập tra cứu người dùng</center>

+ Mục các thiết lập tra cứu người dùng: Kiểu người dùng chọn mặc định, Ngữ cảnh(Contexts): Danh sách các ngữ cảnh mà ở đó những người sử dụng được xác định. Ngăn cách các ngữ cảnh khác nhau bởi dấu ';'. Ví dụ : 'ou=users,o=org; ou=others,o=org'.

![](http://www.moodlevn.esy.es/wp-content/uploads/2015/02/ldap-moodle-3.png)

<center>Hình 6. Thiết lập giáo viên biên soạn và đoạn mã đồng bộ hóa cron</center>

![](http://www.moodlevn.esy.es/wp-content/uploads/2015/02/ldap-moodle-4.png)

<center>Hình 7. Bản đồ hóa dữ liệu</center>

+ Mục “Bản đồ hóa dữ liệu”: Những trường này là tuỳ chọn. Bạn có thể chọn điền trước một số thông tin người dùng Moodle với thông tin từ '''các trường LDAP''' được chỉ ra ở đây. Nếu bạn để các trường này trống, thì không có cái gì được chuyển đổi từ LDAP và các giá trị mặc định của Moodle sẽ được sử dụng để thay thế.

Ví dụ: Tên thường là “givenName” hoặc “displayName”, Họ và tên đệm là “sn”…




# Phụ Kiện Công Nghệ

Ứng dụng thương mại điện tử bán phụ kiện công nghệ. Mã nguồn hiện dùng Java Servlet/JSP, MySQL/JDBI và tích hợp Firebase cho xác thực/tệp ảnh. Repository mặc định là nhánh `ST_2026`.

> Hướng dẫn dựa trên cấu trúc và file mẫu hiện có. Các thông tin cấu hình bí mật không được commit; cần tự tạo các file local bên dưới trước khi chạy.

## Công nghệ

- Java 22, Maven, đóng gói WAR.
- Jakarta Servlet/JSP, JSTL; cần máy chủ tương thích Jakarta Servlet 6.1 (ví dụ Tomcat 11).
- MySQL 8.x, MySQL Connector/J, JDBI.
- Firebase Authentication và Firebase Storage phía trình duyệt; Firebase Admin SDK phía Java.
- Jakarta Mail qua Gmail SMTP (tùy chọn nếu cần gửi mail từ backend).
- Playwright/Node.js cho kiểm thử trình duyệt.

## Chức năng chính

- Cửa hàng: trang chủ, danh sách và chi tiết sản phẩm, danh mục, giỏ hàng, lịch sử đơn hàng.
- Tài khoản: đăng ký/đăng nhập, xác thực email, quên/đặt lại mật khẩu, hồ sơ và ảnh đại diện.
- Đơn hàng: thông tin giao hàng, thanh toán, trạng thái và luồng ký/xác minh.
- Quản trị: sản phẩm/biến thể/ảnh, người dùng, danh mục, đơn hàng, bài viết và nội dung cửa hàng.
- Bài viết và bình luận.

## Yêu cầu

- JDK 22 và Maven 3.9+.
- MySQL 8.x.
- Apache Tomcat tương thích Servlet 6.1 (khuyến nghị Tomcat 11).
- Firebase project nếu dùng xác thực hoặc lưu trữ ảnh.
- Gmail App Password nếu dùng mail sender Jakarta Mail.

## Cấu hình MySQL

`DBProperties` tải `db.properties` từ classpath. Tạo file `src/main/resources/db.properties` trên máy local (không commit):

```properties
db.host=localhost
db.port=3306
db.name=phu_kien_cong_nghe
db.username=YOUR_MYSQL_USERNAME
db.password=YOUR_MYSQL_PASSWORD
```

Tạo database và import schema/dữ liệu mẫu:

```sql
CREATE DATABASE phu_kien_cong_nghe
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

```bash
mysql -u YOUR_MYSQL_USERNAME -p phu_kien_cong_nghe < src/main/resources/phu_kien_cong_nghe.sql
```

**Cảnh báo:** SQL dump có lệnh `DROP TABLE IF EXISTS` và dữ liệu mẫu; chỉ import vào database mới hoặc đã sao lưu. Rà soát/xóa dữ liệu cá nhân trước khi chia sẻ dump. Có thêm `phu_kien_cong_nghe_backup.sql`; hãy xác nhận dump phù hợp với phiên bản ứng dụng trước khi sử dụng.

## Cấu hình Firebase

Ứng dụng có hai phần Firebase cần cấu hình độc lập.

### Firebase Web SDK

1. Tạo project tại [Firebase Console](https://console.firebase.google.com/) và thêm Web App.
2. Bật **Authentication → Sign-in method → Email/Password**.
3. Khởi tạo Firebase Storage và thiết lập Storage Rules có kiểm soát quyền; không mở quyền đọc/ghi công khai để né lỗi permission.
4. Copy `src/main/webapp/js/firebase_template.js` thành `src/main/webapp/js/firebase.js`, điền cấu hình Web App: `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`; `measurementId` có thể bỏ qua nếu không dùng Analytics.

`firebase.js` nằm trong `.gitignore`. Không commit cấu hình môi trường thật. Web API key dùng trên client nhưng cần giới hạn domain/API phù hợp; dữ liệu phải được bảo vệ bằng Firebase Rules.

### Firebase Admin SDK (Java backend)

1. Firebase Console → **Project settings → Service accounts**, tạo khóa service account.
2. Lưu khóa cục bộ với tên `serviceAccountKey.json` trong `src/main/resources/` để template có thể đọc từ classpath.
3. Tạo `FirebaseInitializer.java` từ `FirebaseInitializer_template.java`, đổi tên class tương ứng, giữ đúng package `vn.edu.hcmuaf.fit.pkcn` và xác nhận listener được đóng gói trong WAR.

Không commit khóa service account, không đưa vào frontend hoặc artifact công khai. Nếu khóa đã bị lộ, thu hồi và tạo khóa mới. Production nên dùng Application Default Credentials/secret manager và sửa initializer để lấy credential từ nguồn an toàn thay vì đóng gói trong classpath.

## Cấu hình mail sender

Repository có `EmailUtils_template.java`, dùng `smtp.gmail.com`, cổng `587`, STARTTLS và Jakarta Mail. Đây là template, chưa phải cấu hình thật.

1. Dùng Gmail chuyên dụng cho ứng dụng, bật xác minh 2 bước và tạo **App Password** trong bảo mật tài khoản Google. Không dùng mật khẩu Gmail thông thường.
2. Tạo `EmailUtils.java` từ template; đổi tên class và cập nhật chỗ gọi nếu cần.
3. Đưa địa chỉ gửi và App Password vào biến môi trường/secret manager thay vì ghi cứng trong source (ví dụ `MAIL_FROM`, `MAIL_APP_PASSWORD`); sửa lớp mail sender để đọc các biến đó.
4. Không commit thông tin SMTP. `.gitignore` đã bỏ qua `EmailUtils.java`.

Nếu gửi lỗi, kiểm tra App Password, kết nối mạng/firewall cổng 587 và địa chỉ người nhận. Lưu ý: email xác minh/reset do Firebase Authentication gửi là cấu hình riêng, không dùng SMTP Jakarta Mail trong hướng dẫn này.

## Chạy ứng dụng

1. Clone và vào nhánh mặc định:

   ```bash
   git clone https://github.com/23130390nguyentruongvu/phu_kien_cong_nghe.git
   cd phu_kien_cong_nghe
   git checkout ST_2026
   ```

2. Tạo `src/main/resources/db.properties`, tạo database và import SQL.
3. Tạo `firebase.js` và cấu hình service account nếu cần tính năng Firebase.
4. Tạo/cấu hình `EmailUtils.java` nếu cần gửi mail qua SMTP.
5. Build WAR:

   ```bash
   mvn clean package
   ```

6. Copy `target/pkcn-1.0-SNAPSHOT.war` vào `webapps` của Tomcat 11, khởi động Tomcat rồi truy cập:

   ```text
   http://localhost:8080/pkcn-1.0-SNAPSHOT/
   ```

Tên URL context phụ thuộc tên WAR. `pom.xml` khai báo source/target Java 22, vì vậy hãy build với JDK 22.

## Các file cần có để chạy

| File | Mục đích | Trạng thái |
|---|---|---|
| `pom.xml` | Maven dependencies và cấu hình WAR | Có sẵn |
| `src/main/webapp/WEB-INF/web.xml` | Cấu hình ứng dụng web | Có sẵn |
| `src/main/resources/phu_kien_cong_nghe.sql` | Schema và dữ liệu khởi tạo | Có sẵn; rà soát trước khi import |
| `src/main/resources/db.properties` | Kết nối MySQL | Tự tạo local; không commit |
| `src/main/webapp/js/firebase.js` | Cấu hình Firebase Web SDK | Tạo từ `firebase_template.js`; không commit |
| `src/main/resources/serviceAccountKey.json` | Firebase Admin credentials | Tải từ Firebase; không commit |
| `src/main/java/vn/edu/hcmuaf/fit/pkcn/FirebaseInitializer.java` | Khởi tạo Admin SDK | Tạo từ file template và đổi tên class |
| `src/main/java/vn/edu/hcmuaf/fit/pkcn/utils/EmailUtils.java` | Gửi email SMTP | Tạo từ file template; không commit |

Trong repository đã có các file mẫu `FirebaseInitializer_template.java`, `EmailUtils_template.java` và `firebase_template.js`. Cần kiểm tra class name, package và cách nạp secret sau khi sao chép; một số template chưa hoàn chỉnh để chạy ngay.

## Kiểm thử

```bash
npm ci
npx playwright install
npx playwright test
```

Các test hiện có trong `tests/example.spec.ts` là test mẫu hướng tới `playwright.dev`, chưa kiểm thử chức năng nghiệp vụ của cửa hàng. `package.json` chưa khai báo npm scripts; npm/Playwright không thay Maven để build ứng dụng Java.

## Cấu trúc chính

```text
pom.xml
src/main/java/vn/edu/hcmuaf/fit/pkcn/       # Servlet, controller, DAO, service, model
src/main/java/.../config/                   # Cấu hình JDBI/MySQL
src/main/resources/                         # SQL và cấu hình local
src/main/webapp/WEB-INF/views/              # JSP views
src/main/webapp/WEB-INF/web.xml             # Web deployment descriptor
src/main/webapp/js/                         # JavaScript/Firebase client
src/main/webapp/css/                        # CSS
 tests/                                     # Playwright tests
```

## Lưu ý bảo mật

- Không commit `db.properties`, service-account JSON, App Password, private key hoặc dữ liệu người dùng.
- Không đưa Firebase Admin SDK credentials vào JavaScript phía client.
- Nếu secret từng bị commit hoặc chia sẻ, hãy thu hồi/đổi ngay; xóa file khỏi Git không làm credential cũ an toàn trở lại.
- Áp dụng Firebase Storage Rules và kiểm tra quyền ở backend; không chỉ dựa vào việc ẩn nút trên giao diện.
- Kiểm tra SQL dump và tệp tải lên trước khi triển khai hoặc chia sẻ repository công khai.

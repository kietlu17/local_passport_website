# Local Passport Website

## Giới thiệu
Ứng dụng này minh họa xác thực người dùng với PassportJS, session và MongoDB, có giao diện web sử dụng EJS.

## Cách sử dụng và test API

### 1. Khởi động server
```bash
npm install
node app.js
```
Server mặc định chạy ở cổng 3000.

### 2. Các endpoint chính

- **GET /register**: Hiển thị form đăng ký.
- **POST /auth/register**: Đăng ký tài khoản mới.
- **GET /login**: Hiển thị form đăng nhập.
- **POST /auth/login**: Đăng nhập tài khoản.
- **GET /auth/profile**: Xem thông tin cá nhân (cần đăng nhập).
- **GET /auth/logout**: Đăng xuất.

### 3. Test API bằng Postman hoặc trình duyệt

- Đăng ký: Gửi POST tới `/auth/register` với `{ email, password }`.
- Đăng nhập: Gửi POST tới `/auth/login` với `{ email, password }`.
- Xem profile: Gửi GET tới `/auth/profile` (cần đăng nhập, cookie/session sẽ được lưu).
- Đăng xuất: Gửi GET tới `/auth/logout`.

### 4. Test giao diện web

- Truy cập `/register` để đăng ký.
- Truy cập `/login` để đăng nhập.
- Truy cập `/profile` để xem thông tin cá nhân.

### 5. Hình ảnh minh họa
Nếu có thư mục `public/results`, bạn có thể xem các hình ảnh minh họa kết quả test tại đó:
- login_passed.png
- login_wrong.png
- profile.png
- register.png
- logout.png

## Cấu hình môi trường
Tạo file `.env` với các biến cần thiết, ví dụ:
```
PORT=3000
SESSION_SECRET=your_secret
DB_URI=mongodb://localhost:27017/local_passport_website
```

## Liên hệ
Nếu có thắc mắc, vui lòng liên hệ qua email hoặc tạo issue trên repo.

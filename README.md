# lesson06

## Mô tả
Ứng dụng Node.js sử dụng Express, MongoDB và session để thực hiện đăng ký, đăng nhập, đăng xuất và bảo vệ route thông tin người dùng.

## Cài đặt

1. Clone repository về máy.
2. Cài đặt các package cần thiết:
   ```sh
   npm install
   ```

## Chạy ứng dụng

Khởi động server:
```sh
node app.js
```
Server sẽ chạy tại địa chỉ: [http://localhost:3000](http://localhost:3000)

## Cấu trúc thư mục

- `app.js`: File khởi tạo server và cấu hình middleware.
- `models/User.js`: Định nghĩa schema và model cho người dùng.
- `routes/auth.js`: Các route liên quan đến xác thực (đăng ký, đăng nhập, đăng xuất, profile).
- `package.json`: Danh sách các package phụ thuộc.

## API

### Đăng ký
- `POST /auth/register`
- Body: `{ "username": "yourname", "password": "yourpassword" }`

### Đăng nhập
- `POST /auth/login`
- Body: `{ "username": "yourname", "password": "yourpassword" }`

### Đăng xuất
- `POST /auth/logout`

### Lấy thông tin người dùng (cần đăng nhập)
- `GET /auth/profile`

## Công nghệ sử dụng

- express
- mongoose
- express-session
- connect-mongo
- bcryptjs
- cookie-parser

## Ghi chú

- Đảm bảo MongoDB đang chạy tại `mongodb://localhost:27017/sessionAuth`.
- Để sử dụng cookie bảo mật hơn, hãy chuyển `secure: false` thành `secure: true` khi dùng HTTPS.

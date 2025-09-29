# Lap6 Token Authentication 

Một ứng dụng Node.js đơn giản sử dụng JWT (JSON Web Token) để xác thực người dùng với MongoDB.

## 📋 Mô tả

Ứng dụng này cung cấp các tính năng:
- Đăng ký người dùng với mã hóa mật khẩu
- Đăng nhập và tạo JWT token
- Bảo vệ routes với middleware xác thực
- Token tự động hết hạn sau 10 phút


## ⚙️ Cài đặt và Chạy

### 1. Cài đặt dependencies
```bash
npm install
```

### 2. Khởi động MongoDB
Đảm bảo MongoDB đang chạy trên `mongodb://127.0.0.1:27017`

### 3. Chạy server
```bash
node app.js
```

Server sẽ chạy tại: `http://localhost:3000`


## Hướng dẫn Test với Postman

### Bước 1: Test Profile không có token 

**Request:**
- Sử dụng phương thức GET /api/auth/profile
```json
{
  "email": "honglinh123@gmail.com",
  "password": "12345"
}
```

**Response lỗi:**
```json
{
  "error": "Access denied"
}
```
**Status:** `401 Unauthorized`

<img src="img/profile1.png" alt="" />

*Mục đích: Hiểu được rằng route này cần authentication*

---

### Bước 2: Đăng ký người dùng

**Request:**
- Sử dụng phương thức POST /api/auth/register
```json
{
  "username": "linh",
  "email": "honglinh123@gmail.com",
  "password": "12345"
}
```

**Response thành công:**
```json
{
  "message": "User registered successfully!"
}
```
**Status:** `200 OK`
<img src="img/register.png" alt="" />
---

### Bước 3: Đăng nhập và lấy token

**Request:**
- Sử dụng phương thức POST /api/auth/login
```json
{
  "email": "honglinh123@gmail.com",
  "password": "12345"
}
```

**Response thành công:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY3MDEyMzQ1Njc4OTBhYmNkZWYiLCJpYXQiOjE2OTUwNjc4OTAsImV4cCI6MTY5NTA2ODQ5MH0.xyz..."
}
```
**Status:** `200 OK`

<img src="img/login.png" alt="" />
**⚠️ Quan trọng:** Copy token này để sử dụng cho bước tiếp theo!

---

### Bước 4: Truy cập Profile với token hợp lệ

**Request:**
- Sử dụng phương thức GET /api/auth/profile
- Vào tab **Authorization** -> Chọn **Auth Type** là **Bearer Token**
- Nhập mã Token vừa copy ở bước đăng nhập vào ô
- Nhấn **Send** để gửi request. 

**Response thành công:**
```json
{
  "_id": "670123456789abcdef",
  "username": "linh",
  "email": "honglinh123@gmail.com",
  "__v": 0
}
```
**Status:** `200 OK`
<img src="img/profile2.png" alt="" />

*Mục đích: Xác nhận token hoạt động và truy cập được dữ liệu user*

---

### Bước 5: Test Token Expiration

#### Token hết hạn (sau 10 phút)
- Đợi hơn 10 phút hoặc sửa `expiresIn: '10s'` để test nhanh
- Thực hiện lại request `/api/auth/profile` với cùng token
- **Kết quả:** Status `400`

```json
{
  "error": "Invalid token"
}
```
<img src="img/profile3.png" alt="" />



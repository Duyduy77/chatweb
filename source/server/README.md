# MODULE SERVER

> 📘 *Sinh viên mô tả phần **server** tại đây. Điền đầy đủ theo framework và bài toán của nhóm.*

---

## 🎯 MỤC TIÊU

Server chịu trách nhiệm:
- Xác thực người dùng: Xử lý đăng ký, đăng nhập, đăng xuất 
- Quản lý Người dùng & Tin nhắn: Cho phép người dùng cập nhật ảnh đại diện, lấy danh sách người dùng khác để chat, gửi tin nhắn , và truy xuất lịch sử tin nhắn.
- Xử lý Real-time: Quản lý kết nối Socket.io để theo dõi trạng thái online của người dùng và gửi tin nhắn ngay lập tức đến người nhận nếu họ đang online.
- Lưu trữ: Tương tác với database MongoDB để lưu trữ thông tin người dùng, lịch sử tin nhắn, và sử dụng Cloudinary để lưu trữ ảnh đại diện/ảnh trong tin nhắn.

---

## ⚙️ CÔNG NGHỆ SỬ DỤNG

Thành phần	| Công nghệ
Ngôn ngữ	| Node.js
Framework	| Express.js
Database	| MongoDB (với Mongoose làm ODM)
Real-time	| Socket.io
Xác thực	| JWT & bcrypt.js (để hash mật khẩu)
Lưu trữ file| Cloudinary
---

## 🚀 HƯỚNG DẪN CHẠY

### Cài đặt
```bash
Tạo file.env
    PORT=...
    MONGODB_URI=...
    JWT_SECRET=...
    NODE_ENV=... 
    CLOUDINARY_CLOUD_NAME=...
    CLOUDINARY_API_KEY=...
    CLOUDINARY_API_SECRET=...
```

### Khởi động server
```bash
npm install
npm run dev
```

Server chạy tại: `http://localhost:8080`

---

## 🔗 API
![Result](/statics/API%20server.png)

> **Lưu ý:** Bổ sung các endpoint của nhóm vào bảng trên.

---

## 📦 CẤU TRÚC
```
    ├── server/
    │   ├── README.md
    │   └── src/
    |       ├── controllers
    |       ├── lib
    |       ├── middleware
    |       ├── models
    |       └── routes
```

---

## 🧪 TEST
```bash
# Test API bằng curl
curl http://localhost:8080/auth
```

---

## 📝 GHI CHÚ

- Port mặc định: **8080**
- Có thể thay đổi trong file `.env` hoặc config

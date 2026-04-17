# BÀI TẬP LỚN: LẬP TRÌNH MẠNG  

## [Chat Real-time]

> 📘 *Mẫu README này là khung hướng dẫn. Sinh viên chỉ cần điền thông tin của nhóm và nội dung dự án theo từng mục.*

---

## 🧑‍💻 THÔNG TIN NHÓM

| STT | Họ và Tên | MSSV | Email | Đóng góp |
|-----|-----------|------|-------|----------|
| 1 | Hoàng Thái Duy | B22DCCN147 | duyht.b22cn147@stu.ptit.edu.vn.| Quản lý kết nối và theo dõi trạng thái online/offline, tích hợp logic real time gửi/nhận tin nhắn, hiển thị trạng thái online |
| 2 | Lê Văn Hà      | B22DCCN255 | HaLV.B22CN255@stu.ptit.edu.vn  | Lấy danh sách người dùng , xem tin nhắn cũ, gửi tin nhắn mới |
| 3 | Đỗ  Hoàng Dương | B21DCCN280 | duongdh.B21CN280@stu.ptit.edu.vn | Quản lí authentication |

**Tên nhóm:** Nhóm 03 – Lập trình mạng  
**Chủ đề đã đăng ký:** (Chat Real-Time App)

---

## 🧠 MÔ TẢ HỆ THỐNG

Hệ thống là một ứng dụng Web Chat real-time (thời gian thực) hoàn chỉnh, cho phép người dùng đăng ký, đăng nhập và trò chuyện.

Hệ thống bao gồm:

Backend: Xây dựng bằng Node.js và Express, cung cấp các API (RESTful) để xác thực người dùng, lấy lịch sử tin nhắn và gửi tin nhắn. Đồng thời, server sử dụng Socket.io để thiết lập kết nối WebSocket, cho phép gửi và nhận tin nhắn/trạng thái online ngay lập tức.

Frontend: Xây dựng bằng React (Vite), là giao diện người dùng web. Client gọi API đến server để đăng nhập/đăng ký và sử dụng Socket.io-client để lắng nghe/gửi các sự kiện chat real-time.

Database: Sử dụng MongoDB (Atlas) để lưu trữ thông tin người dùng (User) và tin nhắn (Message).

**Cấu trúc logic tổng quát:**
```
Frontend (React)  <-->  Backend (Node.js/Express)  <-->  Database (MongoDB)
     |                     |
     <---- WebSocket ------>
      (Socket.io)
```

**Sơ đồ hệ thống:**

![System Diagram](./statics/Sơ%20đồ%20hệ%20thống.jpg)



## ⚙️ CÔNG NGHỆ SỬ DỤNG

> Liệt kê công nghệ, framework, thư viện chính mà nhóm sử dụng.

| Thành phần | Công nghệ | Ghi chú |
|------------|-----------|---------|
| Backend | Node.js | Môi trường chạy backend |
|         | Express | Framework web để tạo API |
|         | Socket.io | Thư viện xử lý WebSocket (real-time) |
| Databse | MongoDB | Cơ sở dữ liệu để lưu trữ user, tin nhắn |
|         | JWT |Xác thực người dùng qua JSON Web Token |
|         | Cloudinary |Dịch vụ lưu trữ ảnh (profile, ảnh chat)|
| Frontend | React (Vite) | Thư viện JavaScript để xây dựng UI |
|          | Socket.io-client |Thư viện client để kết nối WebSocket |
|          | Axios |Gửi yêu cầu HTTP đến API của server |
|          | Zustand |Quản lý trạng thái global (người dùng, tin nhắn) |
|          | TailwindCSS + DaisyUI |CSS Framework để tạo giao diện |

---

## 🚀 HƯỚNG DẪN CHẠY DỰ ÁN

### 1. Clone repository
```bash
git clone https://github.com/jnp2018/mid-project-280255147.git
cd mid-project-280255147
```

### 2. Chạy server
```bash
cd source/server
npm install
npm run dev

```

### 3. Chạy client
```bash
cd source/client
npm install
npm run dev
```

### 4. Kiểm thử nhanh
```bash
# Các lệnh test
```

---

## 🔗 GIAO TIẾP (GIAO THỨC SỬ DỤNG)

![Result](/statics/API%20server.png)

---

## 📊 KẾT QUẢ THỰC NGHIỆM

> Đưa ảnh chụp kết quả hoặc mô tả log chạy thử.

Giao diện đăng nhập
![Demo Result](./statics/Đăng%20Nhập.png)


Giao diện Tạo tài khoản
![Demo Result](./statics/Tạo%20tài%20khoản.png)

Giao diện chat
![Demo Result](./statics/Giao%20diện%20chat.png)
![Demo Result](./statics/Giao%20diện%20chat%202.png)
---

## 🧩 CẤU TRÚC DỰ ÁN
```
assignment-network-project/
├── README.md
├── INSTRUCTION.md
├── statics/
│   ├── Giao diện chat.png
|   ├── Tạo tài khoản.png
|   ├── Đăng nhập.png
|   ├── Sơ đồ hệ thống.png
│   └── Giao diện chat 2.png
└── source/
    ├── .gitignore
    ├── client/
    │   ├── README.md
    │   └── src/
    |       ├── assets
    |       ├── components
    |       ├── constants
    |       ├── lib
    |       ├── pages
    |       └── store
    ├── server/
    │   ├── README.md
    │   └── src/
    |       ├── controllers
    |       ├── lib
    |       ├── middleware
    |       ├── models
    |       └── routes
    └── (các module khác nếu có)
```

---

## 🧩 HƯỚNG PHÁT TRIỂN THÊM

> Ý tưởng mở rộng hoặc cải tiến hệ thống.

- [ ] Cải thiện giao diện người dùng
- [ ] Thêm tính năng chat nhóm
- [ ] Thêm tính năng video call
- [ ] Tối ưu hóa hiệu suất gửi ảnh
- [ ] Triển khai trên cloud

---

## 📝 GHI CHÚ

- Repo tuân thủ đúng cấu trúc đã hướng dẫn trong `INSTRUCTION.md`.
- Đảm bảo test kỹ trước khi submit.

---

## 📚 TÀI LIỆU THAM KHẢO
[1] Techmaster, "Xây dựng ứng dụng chat realtime," Techmaster.vn, 2024. [Trực tuyến]. 
Available: https://techmaster.vn/posts/38005/xay-dung-ung-dung-chat-realtime. 
[2] T. D. Hiếu, "chat-realtime," GitHub, 2023. [Trực tuyến]. 
Available: https://github.com/taduyhieu/chat-realtime.
> 

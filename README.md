# ZALOR – Ứng dụng chat thời gian thực

Ứng dụng nhắn tin theo phong cách Zalo, xây bằng **MERN stack** và **Socket.io**. Hỗ trợ chat 1-1, chat nhóm, kết bạn, gửi ảnh/video/file và hiển thị trạng thái online theo thời gian thực.

## Tính năng

### Tài khoản
- Đăng ký, đăng nhập bằng **JWT**, mật khẩu băm bằng **bcrypt**
- Cập nhật hồ sơ và ảnh đại diện (lưu trên **Cloudinary**)
- Đổi mật khẩu, cài đặt tài khoản, xóa tài khoản

### Bạn bè
- Tìm kiếm người dùng
- Gửi, chấp nhận, từ chối lời mời kết bạn
- Danh sách bạn bè, tìm kiếm trong danh sách bạn bè

### Nhắn tin
- Chat **1-1** và **chat nhóm** theo thời gian thực
- Hỗ trợ nhiều loại tin nhắn: văn bản, **emoji**, hình ảnh, video, file
- Trạng thái **đã xem**
- **Thu hồi**, chỉnh sửa, xóa tin nhắn
- Hiển thị trạng thái **online/offline** của bạn bè

### Nhóm
- Tạo nhóm, đổi tên và ảnh đại diện nhóm
- Thêm, xóa thành viên, rời nhóm
- Giải tán nhóm

## Kiến trúc thời gian thực

Server Socket.io chạy chung với Express:

| Sự kiện | Mô tả |
|---|---|
| `userConnected` | Client báo người dùng đã online. Server cập nhật trạng thái và phát `userStatus` cho mọi người |
| `joinRoom` | Tham gia phòng chat (cuộc trò chuyện 1-1 hoặc nhóm) để nhận tin nhắn mới |
| `disconnect` | Cập nhật trạng thái offline và phát `userStatus` |

## Công nghệ

| Phần | Công nghệ |
|---|---|
| Frontend | React, React Router, Axios, Socket.io-client, emoji-picker-react |
| Backend | Node.js, Express, Socket.io, Mongoose, JWT, bcrypt, Multer, Cloudinary |
| Cơ sở dữ liệu | MongoDB |

## Mô hình dữ liệu

- **User**: thông tin tài khoản, ảnh đại diện, trạng thái online
- **FriendRequest**: lời mời kết bạn và trạng thái
- **Group**: tên nhóm, ảnh đại diện, danh sách thành viên
- **Message**: người gửi, người nhận (user hoặc group), loại tin nhắn (`text`, `image`, `video`, `emoji`, `file`), trạng thái đã xem, đã thu hồi

## REST API

Backend chạy tại `http://localhost:5000/api`:

| Nhóm | Endpoint chính |
|---|---|
| `/auth` | `POST /register`, `POST /login`, `PUT /me/password`, `PUT /me/settings`, `DELETE /me` |
| `/users` | `GET /me`, `PUT /me` (cập nhật avatar), `GET /search`, `GET /:id` |
| `/friends` | `GET /search`, `POST /requests`, `GET /requests`, `PATCH /requests/:requestId` (chấp nhận/từ chối), `GET /`, `GET /search-friends` |
| `/groups` | `POST /`, `GET /`, `PATCH /:groupId`, `POST /:groupId/members`, `DELETE /:groupId/members/:memberId`, `DELETE /:groupId/members` (rời nhóm), `DELETE /:groupId` |
| `/messages` | `POST /`, `GET /:receiverId`, `POST /mark-read/:receiverId`, `PUT /:messageId`, `DELETE /:messageId` |

## Cài đặt và chạy

**Yêu cầu:** Node.js ≥ 16, MongoDB (local hoặc MongoDB Atlas), tài khoản Cloudinary.

### Backend
```bash
cd backend
npm install
```

Tạo file `backend/.env`:
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/zalor
JWT_SECRET=your_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

```bash
node server.js
```

### Frontend
```bash
cd frontend
npm install
npm start
```

Mở `http://localhost:3000`.

## Cấu trúc thư mục

```
├── backend/
│   ├── config/         # Cấu hình Cloudinary
│   ├── middleware/     # Xác thực JWT, Multer upload
│   ├── models/         # User, FriendRequest, Group, Message
│   ├── routes/         # auth, users, friends, groups, messages
│   └── server.js       # Express + Socket.io
└── frontend/src/
    ├── pages/          # Home (chat), Friends, CreateGroup, EditGroup, Profile, Settings, Login, Register
    ├── services/       # Cấu hình Axios
    └── AuthContext.js  # Quản lý trạng thái đăng nhập
```

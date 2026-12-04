# ZALOR – Real-time Chat Application

A Zalo-style messaging app built with the **MERN stack** and **Socket.io**. It supports one-to-one and group chat, friend requests, image/video/file sharing, and real-time online status.

## Features

### Account
- Register and log in with **JWT**, passwords hashed with **bcrypt**
- Update profile and avatar (stored on **Cloudinary**)
- Change password, account settings, delete account

### Friends
- Search users
- Send, accept, and decline friend requests
- Friend list with search

### Messaging
- Real-time **one-to-one** and **group** chat
- Multiple message types: text, **emoji**, images, videos, files
- **Read** status
- **Recall**, edit, and delete messages
- Friends' **online/offline** status

### Groups
- Create groups, change group name and avatar
- Add or remove members, leave a group
- Delete a group

## Real-time Architecture

The Socket.io server runs alongside Express:

| Event | Description |
|---|---|
| `userConnected` | Client reports the user is online. The server updates the status and broadcasts `userStatus` |
| `joinRoom` | Join a chat room (one-to-one or group) to receive new messages |
| `disconnect` | Marks the user offline and broadcasts `userStatus` |

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, React Router, Axios, Socket.io-client, emoji-picker-react |
| Backend | Node.js, Express, Socket.io, Mongoose, JWT, bcrypt, Multer, Cloudinary |
| Database | MongoDB |

## Data Model

- **User**: account info, avatar, online status
- **FriendRequest**: friend request and its status
- **Group**: group name, avatar, members
- **Message**: sender, receiver (user or group), message type (`text`, `image`, `video`, `emoji`, `file`), read status, recalled flag

## REST API

The backend runs at `http://localhost:5000/api`:

| Group | Main endpoints |
|---|---|
| `/auth` | `POST /register`, `POST /login`, `PUT /me/password`, `PUT /me/settings`, `DELETE /me` |
| `/users` | `GET /me`, `PUT /me` (update avatar), `GET /search`, `GET /:id` |
| `/friends` | `GET /search`, `POST /requests`, `GET /requests`, `PATCH /requests/:requestId` (accept/decline), `GET /`, `GET /search-friends` |
| `/groups` | `POST /`, `GET /`, `PATCH /:groupId`, `POST /:groupId/members`, `DELETE /:groupId/members/:memberId`, `DELETE /:groupId/members` (leave group), `DELETE /:groupId` |
| `/messages` | `POST /`, `GET /:receiverId`, `POST /mark-read/:receiverId`, `PUT /:messageId`, `DELETE /:messageId` |

## Getting Started

**Requirements:** Node.js ≥ 16, MongoDB (local or MongoDB Atlas), a Cloudinary account.

### Backend
```bash
cd backend
npm install
```

Create `backend/.env`:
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

Open `http://localhost:3000`.

## Project Structure

```
├── backend/
│   ├── config/         # Cloudinary config
│   ├── middleware/     # JWT auth, Multer upload
│   ├── models/         # User, FriendRequest, Group, Message
│   ├── routes/         # auth, users, friends, groups, messages
│   └── server.js       # Express + Socket.io
└── frontend/src/
    ├── pages/          # Home (chat), Friends, CreateGroup, EditGroup, Profile, Settings, Login, Register
    ├── services/       # Axios config
    └── AuthContext.js  # Auth state management
```

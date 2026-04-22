# Whiteboard App

A real-time collaborative whiteboard application where users can create, draw, and share canvases with others.

## Features
- ✏️ Drawing tools — pencil, shapes, arrows, text, eraser
- 🎨 Stroke color and brush size customization
- 🔄 Undo / Redo support
- 👥 Share canvas with other users via email
- 💾 Canvas saved to MongoDB in real-time
- 🔐 User authentication with JWT

## Tech Stack
**Frontend:** React, Socket.io-client, Rough.js, Perfect Freehand, Tailwind CSS  
**Backend:** Node.js, Express, Socket.io, MongoDB, Mongoose, JWT

## Getting Started

### Backend
```bash
cd backend
npm install
node server.js
```

### Frontend
```bash
cd whiteboard-tutorial
npm install
npm start
```

App runs on `http://localhost:3000`

## Environment Variables
Create a `backend/.env` file:
```
MONGO_URL=your_mongodb_connection_string
```

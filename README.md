<p align="center">
  <img src="assets/card.svg" alt="Beplore — Social media app" width="100%">
</p>

# Beplore

A social media application: a React (Vite) single-page frontend backed by an Express API.

## Features

- Users, authentication and profiles (JWT access/refresh tokens, bcrypt)
- Posts with image uploads (Multer + Cloudinary)
- Comments, likes on posts and comments
- Followers / following
- Notifications, delivered in real time over Socket.IO
- MySQL models via Sequelize alongside MongoDB models via Mongoose

## Tech stack

React 18 · Vite · Chakra UI · Recoil · React Router · Socket.IO client
Node.js · Express · Socket.IO · Sequelize + MySQL · Mongoose + MongoDB ·
Cloudinary · Multer · JSON Web Tokens

## Getting started

### Backend

```bash
cd backend
npm install
cp env.example .env   # MySQL, MongoDB, JWT secrets and Cloudinary URL
npm run dev           # nodemon app.js
```

Environment variables are listed in `backend/env.example`:

- MongoDB: `MONGODB_URI`, `MONGODB_URI_REPLICATION`
- Tokens: `ACCESS_TOKEN_KEY_SECRET`, `REFRESH_TOKEN_KEY_SECRET`
- Cloudinary: `CLOUDINARY_URL`, `CLOUDINARY_API_SECRET`
- MySQL: `MYSQL_DB_PORT`, `MYSQL_DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_CONNECTION_LIMIT`
- Server: `SERVER_PORT`, `NODE_ENV`

### Frontend

```bash
cd frontend
npm install
npm run dev           # Vite dev server
```

## Project layout

```
backend/
  app.js              Express entry point
  routes/             user, post, comment, notification
  controllers/        request handlers
  services/           business logic and uploads (Cloudinary)
  models/             Mongoose models + models/mysql (Sequelize)
  middlewares/        verifyToken
  socket/             Socket.IO server (online users, real-time notifications)
  configs/            MySQL, MongoDB, Cloudinary, Multer
  uploads/            sample uploaded images
frontend/
  src/
    pages/ components/ atoms/ hooks/ context/
    App.jsx main.jsx
```

## License

MIT

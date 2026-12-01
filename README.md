# Chatter

A real-time chat app with one-to-one and group conversations, live presence, a shared notebook for every chat, and Google sign-in.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)

## Features

- **Real-time messaging** over Socket.IO, with typing indicators, read receipts, online status and "last seen".
- **Group chats.** Create groups, add or remove members, leave, and hand over the admin role.
- **Message actions.** Edit, delete and react to messages, and send images (stored on Cloudinary).
- **Shared notebook** in every direct chat: notes, memories, links and a to-do list that both people can edit.
- **Sign in** with email and password or with Google. Sessions use JWTs in HTTP-only cookies.
- **Personalisation.** Multiple themes, chat backgrounds, browser notifications and a profile picture.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React, Vite, Zustand, React Router, Tailwind CSS + daisyUI, Axios, Socket.IO client |
| Backend | Node.js, Express, Socket.IO, Mongoose, JSON Web Tokens, bcrypt |
| Services | MongoDB Atlas, Cloudinary (images), Google Identity Services |
| Deployment | Nginx + PM2 on a VPS (see [docs/DEPLOYMENT_VPS_HOSTINGER.md](docs/DEPLOYMENT_VPS_HOSTINGER.md)) |

## Project structure

```text
backend/
  src/
    controllers/   auth and message handlers
    models/        User, Message, Group, SharedNote
    routes/        /api/auth and /api/messages
    lib/           database, Socket.IO, Cloudinary, Google auth, validation
    middleware/    JWT route protection
frontend/
  src/
    pages/         Home, Login, Sign up, Profile, Settings
    components/    chat window, sidebar, group modals, shared notebook
    store/         Zustand stores (auth, chat, theme)
docs/              deployment and Google sign-in setup guides
```

## Running locally

You need Node.js 18+, a MongoDB database (local or Atlas) and a Cloudinary account.

```bash
# 1. Install dependencies
npm install --prefix backend
npm install --prefix frontend

# 2. Configure the backend
cp backend/.env.example backend/.env
#    then fill in MONGODB_URI, JWT_SECRET and the Cloudinary keys

# 3. Start the API (port 5001) and the web app (port 5173) in two terminals
npm run dev --prefix backend
npm run dev --prefix frontend
```

Open http://localhost:5173. To enable Google sign-in, follow [docs/GOOGLE_SIGN_IN_SETUP.md](docs/GOOGLE_SIGN_IN_SETUP.md).

### Production build

```bash
npm run build   # installs both apps and builds the frontend
npm start       # serves the API and, when NODE_ENV=production, the built frontend
```

## Tests

```bash
npm test --prefix backend
```

The tests cover Google ID-token verification: valid tokens, tokens issued for a different app, expired tokens and tampered signatures.

## License

[MIT](LICENSE) © Amanpal Singh

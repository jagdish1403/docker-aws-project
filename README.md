# Docker + AWS Collaborative Code Editor

A real-time collaborative code editor built with React (Vite), Monaco Editor, Yjs, Socket.IO, Node.js, and Express, containerized with Docker for AWS deployment.

## Tech Stack
- **Frontend:** React, Vite, Tailwind CSS, Monaco Editor, Yjs, y-monaco
- **Backend:** Node.js, Express, Socket.IO, y-socket.io
- **DevOps:** Docker, AWS

## How to Run Locally

### Backend
```bash
cd Backend
npm install
npm start

cd Frontend
npm install
npm run dev

git add README.md
git commit -m "Add README"
git push

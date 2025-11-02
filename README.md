# Health and Fitness (MERN)

Full-stack fitness tracker built with React (Vite), Tailwind CSS, Node.js/Express, and MongoDB.

## Project Structure

```
Health-and-Fitness/
  backend/
  frontend/
```

- Backend: Express API with JWT auth and MongoDB (Mongoose)
- Frontend: Vite + React + React Router + Axios + Tailwind

## Prerequisites
- Node.js 18+
- MongoDB running locally (Compass optional)

## Getting Started

1) Start MongoDB locally. Database will be created on demand at `health_and_fitness_db`.

2) Backend
```
cd backend
npm install
# create .env (see below)
npm run dev
```

3) Frontend
```
cd frontend
npm install
npm run dev
```

Open the frontend URL shown by Vite (usually `http://localhost:5173`).

### Backend .env example
Create `backend/.env` with:
```
MONGO_URI=mongodb://localhost:27017/health_and_fitness_db
JWT_SECRET=your_jwt_secret_here
PORT=5000
```

### MongoDB Compass
Connect to `mongodb://localhost:27017` and browse the `health_and_fitness_db` database.

## Test Flow
- Register a user
- Login to receive JWT (stored in localStorage automatically)
- Create a workout, a diet entry, and a progress log
- View Dashboard summaries
- Logout

## Scripts
- Backend: `npm run dev` (nodemon), `npm start`
- Frontend: `npm run dev`, `npm run build`, `npm run preview`

## Notes
- API base URL assumed: `http://localhost:5000/api`
- All React files use `.jsx` (no TypeScript)
- Tailwind CSS configured for `./index.html` and `./src/**/*.{js,jsx}`

## Build for local production (optional)
1) Build frontend:
```
cd frontend && npm install && npm run build
```
2) Copy `frontend/dist` to `backend/client` (server auto-serves it when `NODE_ENV=production`).
3) Run backend in production mode:
```
cd ../backend && npm install && set NODE_ENV=production && node server.js
```

# ECOVISION · KisanBazaar v1

A farm-to-market marketplace for farmers, buyers, and administrators.

## What runs where

The [React application](./frontend/App.tsx) uses a [sample product catalog](./frontend/mock/products.ts) and keeps cart state in browser storage. The [Express API](./backend/index.js) handles accounts and authentication with MongoDB. Use the product flows to explore the interface with demo data.

See the [frontend architecture](./frontend/ARCHITECTURE.md) for the module layout.

## Project structure

```text
KisanBazaar-v1/
├── frontend/
│   ├── App.tsx
│   ├── components/
│   ├── features/
│   ├── pages/
│   ├── services/
│   ├── store/
│   ├── public/
│   ├── package.json
│   ├── index.html
│   ├── vite.config.ts
│   └── tsconfig*.json
├── backend/
│   ├── index.js
│   ├── auth.js
│   ├── config/
│   ├── models/
│   └── package.json
└── README.md
```

All React, TypeScript, Vite, and frontend static files are inside `frontend/`.
All Express, authentication, MongoDB, and backend files are inside `backend/`.

## Backend setup

Create the local environment file:

```powershell
Copy-Item backend/.env.example backend/.env
```

Set the MongoDB and JWT values in `backend/.env`, then run:

```powershell
cd backend
npm install
npm run dev
```

The backend health check is available at:

```text
http://localhost:4000/api/health
```

## Frontend setup

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the frontend at `http://localhost:5173`.

For Render Static Site, add this rewrite rule so direct routes such as `/login`
load the React application:

```text
Source: /*
Destination: /index.html
Action: Rewrite
```

The deployed frontend uses `https://kisanbazaar-v1-backend.onrender.com/api` by default. Set
`frontend/.env` with `VITE_API_URL` to override the API URL when needed.

For the deployed backend, set the Render environment variable
`CLIENT_ORIGIN` to the actual frontend origin and any local origin you use, separated by a comma.
To enable the demo buttons on the deployed login page, also set
`SEED_DEMO_USERS=true`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD`. Demo access is
explicitly disabled when `SEED_DEMO_USERS` is not true.

Authentication uses one JWT access token. The frontend stores it locally and sends
it as an `Authorization: Bearer` header. There is no refresh token or token expiry.

## Run both services

From the frontend folder:

```powershell
cd frontend
npm run dev:full
```

## Validation

Run these commands from `frontend/`:

```powershell
npm run build
npm run lint
```

The backend requires `MONGODB_URI` and `JWT_SECRET` before it can start.
Never commit `backend/.env` or any real credentials.

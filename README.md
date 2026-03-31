# Book Review App

A simple book review app built with React and Express.

## Setup

### Backend
```bash
cd server
npm install
cp .env.example .env
npm run dev
```

### Frontend
```bash
cd client
npm install
npm run dev
```

The frontend runs on `http://localhost:5173` and proxies API requests to `http://localhost:5000`.

## Branches

| Branch | Environment |
|---|---|
| `develop` | Development |
| `staging` | Staging |
| `main` | Production |

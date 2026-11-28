# WorldWise

WorldWise is a travel journal for keeping track of the cities you have visited. Explore an interactive map, save places with notes and memories, and browse your trips by city or country.

## Features

- Interactive map for viewing saved cities and adding new places
- City and country lists with trip notes and memories
- Account signup and login, including Google sign-in
- Password reset by email
- Profile management and avatar uploads

## Tech stack

- **Frontend:** React 18, Vite, React Router, Leaflet / React Leaflet
- **Backend:** Node.js, Express 5, MongoDB, Mongoose
- **Integrations:** Google OAuth, Cloudinary, SMTP email

## Project structure

```text
frontend/   React application
backend/    Express API and MongoDB models
```

## Requirements

- Node.js and npm
- A MongoDB database

## Run locally

### 1. Configure the backend

In `backend`, copy `.env.example` to `config.env` and set the required values:

```env
PORT=8000
NODE_ENV=development
DB_URL=mongodb+srv://<username>:<db_password>@<cluster>/<database>?retryWrites=true&w=majority
DB_PASSWORD=your_mongodb_password
JWT_STRING=replace-with-a-long-random-secret
JWT_EXPIRES=90d
```

Replace the MongoDB placeholders with your connection details. `DB_URL` must contain the `<db_password>` placeholder; the server replaces it with `DB_PASSWORD`.

Install dependencies and start the API:

```bash
cd backend
npm install
node server.js
```

The API is available at `http://localhost:8000/api/v1`.

### 2. Configure and run the frontend

In `frontend`, copy `.env.example` to `.env.local`. Set `VITE_API_URL` if your backend uses a different address, and set `VITE_GOOGLE_CLIENT_ID` to your Google OAuth web client ID if using Google sign-in.

Install dependencies and start Vite:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (by default, `http://localhost:5173`).

### Optional backend integrations

The backend `.env.example` also lists settings for Google sign-in, Cloudinary avatar uploads, and SMTP password-reset email. Configure the relevant credentials in `backend/config.env` to enable those services.

## Useful commands

Run these from their respective directories:

| Directory | Command | Description |
| --- | --- | --- |
| `frontend` | `npm run dev` | Start the frontend development server |
| `frontend` | `npm run build` | Create a production frontend build |
| `frontend` | `npm run lint` | Lint the frontend |
| `frontend` | `npm run preview` | Preview the production build |
| `backend` | `node server.js` | Start the API server |
| `backend` | `npm test` | Run backend tests |

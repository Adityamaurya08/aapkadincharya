# AapkaDINACHARYA

AapkaDINACHARYA is a full-stack daily task manager built with a static frontend and a Node.js/Express backend. It focuses on simple task planning, account-based task storage, notes, feedback collection, and a friendly productivity experience with Hindi-first touches.

## Features

- User signup, login, profile lookup, and password change with JWT-based auth
- Personal task dashboard with categories, priorities, start dates, due dates, and completion tracking
- Filters for active, completed, and overdue tasks
- Built-in notes system for saving formatted personal notes
- Feedback form and informational pages like Learn, Gallery, and About
- Chat assistant UI (`GOPICHANDRA`) plus motivational widgets and celebration effects
- Responsive frontend served directly by the Express backend

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js, Express
- Database: MongoDB with Mongoose
- Auth: JSON Web Tokens (`jsonwebtoken`) + `bcryptjs`

## Project Structure

```text
project2/
|-- backend/
|   |-- server.js
|   |-- package.json
|   |-- data/
|   |-- .env
|-- frontend/
|   |-- index.html
|   |-- auth.html
|   |-- learn.html
|   |-- gallery.html
|   |-- about.html
|   |-- app.js
|   |-- auth.js
|   |-- style.css
|   |-- pages.css
|   |-- assets/
|-- README.md
```

## Local Setup

### 1. Install backend dependencies

```powershell
cd backend
npm install
```

### 2. Create or update `backend/.env`

Use environment variables like these:

```env
PORT=5000
JWT_SECRET=your_jwt_secret_here
MONGO_URI=your_mongodb_connection_string
```

### 3. Start the server

For development:

```powershell
cd backend
npm run dev
```

For normal run:

```powershell
cd backend
npm start
```

### 4. Open the app

Visit:

```text
http://localhost:5000
```

The backend serves the frontend pages directly, so you do not need a separate frontend dev server for this project.

## Main Pages

- `/` - main task dashboard
- `/auth` - login and signup
- `/learn` - learning resources and product walkthroughs
- `/gallery` - feature showcase and screenshots
- `/about` - app story, contact, and feedback

## API Overview

### Auth

- `POST /api/auth/signup`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `POST /api/auth/change-password`

### Tasks

- `GET /api/todos`
- `POST /api/todos`
- `DELETE /api/todos/:id`
- `DELETE /api/todos`

### Notes

- `GET /api/notes`
- `POST /api/notes`
- `DELETE /api/notes/:id`

### Other

- `POST /api/chat`
- `POST /api/feedback`
- `GET /api/health`

## Notes

- The frontend currently calls the API with relative paths like `/api/...`, which works because the Express server serves both API and page routes.
- The chat endpoint currently returns a basic echoed response from the backend, while the richer assistant behavior is handled in the frontend.
- MongoDB must be available for the app to start correctly because `server.js` connects on startup.

## Future Improvements

- Add an `.env.example` file for safer setup
- Add update endpoints for notes and richer API docs
- Add automated tests for auth and task flows
- Deploy frontend and backend with environment-based configuration

## Author

Built as the `AapkaDINACHARYA` productivity project.

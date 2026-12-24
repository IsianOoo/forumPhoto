# forumPhoto

A community app for photographers: share photos, take part in competitions and follow courses. Built by a team of two as a university project.

## Features

- Accounts with JWT login and passwords hashed with bcrypt
- Photo gallery with likes and comments
- Competitions: join with a photo, vote, and a scheduled job picks the winner after the end date
- Courses with difficulty levels, categories and thumbnails
- User and admin roles
- API documentation in Swagger

## Tech stack

| Part | Built with |
|---|---|
| Client | React, Vite, React Router, Axios, Tailwind CSS |
| Server | Node.js, Express, Mongoose, Multer, node-cron |
| Database | MongoDB |

## Running it locally

You need Node.js and a MongoDB database, local or in MongoDB Atlas.

**Server**

```bash
cd server
npm install
cp .env.example .env   # then fill in MONGO_URL and JWT_SECRET
npm start
```

The API runs at `http://localhost:8000`, with documentation at `http://localhost:8000/api-docs`.

**Client**

```bash
cd client
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

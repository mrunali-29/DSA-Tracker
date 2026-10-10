# DSA Tracker

A full-stack web app that helps students practise **Data Structures & Algorithms** through topic-wise quizzes and track their progress over time.

Users sign up, take quizzes across 10 DSA topics, and see their best scores, progress bars and an earned badge on their profile.

## Features

- **Topic-wise quizzes** — Arrays, Linked Lists, Stacks, Queues, Trees, Graphs, Searching, Sorting, Strings and Recursion
- **Progress tracking** — best score per topic is saved and shown with progress bars
- **User profiles** — name, role, age, registration date and badge (e.g. *Newbie*)
- **Authentication** — sign up / login with passwords hashed using `bcryptjs`
- **Forgot password** — a reset code is emailed to the user via Nodemailer
- **Practice question list** for Linked Lists

## Tech Stack

| Layer    | Technology                                  |
| -------- | ------------------------------------------- |
| Frontend | React 18, React Router, React-Bootstrap     |
| Backend  | Node.js, Express                            |
| Database | MongoDB with Mongoose                       |
| Other    | bcryptjs (password hashing), Nodemailer (email) |

## Project Structure

```
DSA-Tracker/
├── client/            # React frontend
│   └── src/
│       ├── components/   # Landing page, auth pages, quizzes, profile, navbar
│       └── images/
└── server/            # Express API
    └── server.js         # routes, MongoDB schemas, email logic
```

## Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB running locally (or a MongoDB Atlas connection string)

### 1. Clone the repo
```bash
git clone https://github.com/mrunali-29/DSA-Tracker.git
cd DSA-Tracker
```

### 2. Start the backend
```bash
cd server
npm install
cp .env.example .env      # then fill in your values
npm start                 # runs on http://localhost:3001
```

Environment variables (`server/.env`):

| Variable      | Description                                      |
| ------------- | ------------------------------------------------ |
| `PORT`        | Server port (default `3001`)                     |
| `QUIZ_DB_URI` | MongoDB URI for the quiz questions database      |
| `USER_DB_URI` | MongoDB URI for the users database               |
| `EMAIL_USER`  | Gmail address used to send password-reset codes  |
| `EMAIL_PASS`  | Gmail [app password](https://support.google.com/accounts/answer/185833) for that address |

### 3. Start the frontend
```bash
cd client
npm install
npm start                 # opens http://localhost:3000/dsatracker
```

## API Overview

| Method | Endpoint                                          | Purpose                    |
| ------ | ------------------------------------------------- | -------------------------- |
| POST   | `/dsatracker/signup`                              | Create an account          |
| POST   | `/dsatracker/login`                               | Log in                     |
| POST   | `/dsatracker/login/forgotpassword`                | Email a reset code         |
| POST   | `/dsatracker/login/resetpassword`                 | Set a new password         |
| POST   | `/dsatracker/userprofile/:username`               | Get profile data           |
| GET    | `/dsatracker/quizscore/:topic/:username`          | Get best score for a topic |
| POST   | `/dsatracker/setbestscore/:topic/:username`       | Save a new best score      |

## Future Improvements

- Move quiz questions for every topic into the database
- JWT-based authentication
- Deploy frontend and backend
- Leaderboard across users

## Author

**Mrunali Bhagyawant** — [GitHub](https://github.com/mrunali-29)

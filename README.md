# Acebook (MERN Stack) – Team Umbrella ☂️

I took part building this app as part of a group project the Makers Bootcamp using the MERN stack (MongoDB, Express, React, Node.js). The goal was to take an existing codebase and collaboratively improve, extend, and understand its architecture as a team.

## Live Demo: ➡️ ⬅️

## 🚀 Project Overview

Acebook is a simple social media-style application where users can:

- Sign up and log in
- Create and view posts
- Interact with content via a frontend React app connected to a backend API

The project is split into two separate applications:

-> **Frontend** – React (Vite)\
-> **Backend** – Node.js + Express API

These communicate via HTTP requests and must be run independently.

## 👩🏼‍💻 My Contributions

Working on this as part of a group, I focused on:

- Building and styling the pre-login pages (signup & login)
- Developing the /post page
  Frontend functionality and UI
  Backend integration and data handling
  Improving overall styling and user experience across these areas

## 🧱 Project Structure

```
/frontend   → React application (Vite)
/api        → Express backend server
```

Additional architecture and technical details can be found in:

```
DOCUMENTATION.md
```

## 🗂️ Project Management

To manage the responsibilities and stages of individual tickets, we used a **Trello** board (very similar to Jira).

## ⚙️ Getting Started

#### 1. Prerequisites

Make sure you have:

- Node.js (v20 recommended)
- NVM (Node Version Manager)
- MongoDB

To install Node (via NVM)

```bash
brew install nvm
nvm install 20
```

#### 2. Clone the Repository

```bash
git clone <repo name>
cd cd acebook-<team-name>
```

#### 3. Install Dependencies

```bash
cd frontend
npm install

cd ../api
npm install
```

#### 4. Install MongoDB

```bash
brew tap mongodb/brew
brew install mongodb-community@8.0
brew services start mongodb-community@8.0
```

#### 5. Environment Variables

Create two .env files:

/frontend/.env

```env
VITE_BACKEND_URL="http://localhost:3000"
```

/api/.env

```env
MONGODB_URL="mongodb://0.0.0.0/acebook"
NODE_ENV="development"
JWT_SECRET="secret"
```

## ▶️ Running the App

Start the backend:

```bash
cd api
npm run dev
```

Start the frontend (in a new terminal):

```bash
cd frontend
npm run dev
```

## 🌐 Using the App

Sign up: http://localhost:5173/signup
Log in: http://localhost:5173/login

Once logged in, you can create posts (via the UI or tools like Postman depending on implementation) and view them in the app.

## ✔ Learning Goals

This project focused on:

✔ Understanding and extending an existing codebase\
✔ Full-stack development with MERN stack\
✔ Team collaboration and version control workflows\
✔ Structuring frontend/backend communication

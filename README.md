# BlogSpace — Full-Stack Blog Platform with Comments

A complete blogging platform: user registration/login (JWT auth), create/edit/delete
posts, and a comment section — built with Express + SQLite on the backend and
plain HTML/CSS/JS on the frontend (no build step required).

## Tech Stack
- **Backend:** Node.js, Express, JWT (jsonwebtoken), bcryptjs, express-validator
- **Database:** MongoDB (via Mongoose) — works with MongoDB Atlas or a local MongoDB instance
- **Frontend:** Vanilla HTML/CSS/JS with a tiny hash-router (served as static files by Express)

## Folder Structure
```
blog-platform/
├── backend/
│   ├── config/db.js          # SQLite connection + table creation
│   ├── middleware/auth.js    # JWT verification middleware
│   ├── models/                # User, Post, Comment DB queries
│   ├── routes/                # auth.js, posts.js (REST endpoints)
│   ├── server.js              # App entry point
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── index.html
    ├── css/style.css
    └── js/api.js, app.js
```

## Step-by-Step: Setup & Run

### 1. Prerequisites
- Node.js (any LTS version, v18+)
- A MongoDB database — either a local MongoDB install or a free MongoDB Atlas cluster

### 2. Get the code onto your machine
Unzip/copy the `blog-platform` folder, or if it's in a repo:
```bash
git clone <your-repo-url>
cd blog-platform
```

### 3. Configure environment variables
```bash
cd backend
cp .env.example .env
```
Open `.env` and set your real values:
```
MONGO_URI=your_mongodb_connection_string_here
JWT_SECRET=a_long_random_secret_string
PORT=5000
```
> ⚠️ Never commit `.env` to git or paste your real `MONGO_URI`/`JWT_SECRET` anywhere public — `.gitignore` already excludes it.

### 4. Install dependencies
```bash
npm install
```

### 5. Run the server
```bash
npm start
```
You should see:
```
MongoDB connected
Server running on http://localhost:5000
```
If you see a connection error instead, double check `MONGO_URI` in `.env` and that your
current IP is allow-listed in MongoDB Atlas (Network Access → Add IP Address).

### 6. Open the app
Go to **http://localhost:5000** in your browser. The Express server serves both the
API (`/api/...`) and the frontend static files from the same port — no second server needed.

### 7. Try it out
1. Click **Register**, create an account.
2. Click **New Post**, write something, publish it.
3. Open the post and add a comment.
4. Edit or delete your own post/comments (only the owner sees those buttons).
5. Log out and log back in — your posts/comments persist in `blog.db`.

## REST API Reference

| Method | Endpoint                              | Auth required | Description              |
|--------|----------------------------------------|----------------|---------------------------|
| POST   | `/api/auth/register`                   | No             | Create account            |
| POST   | `/api/auth/login`                      | No             | Login, returns JWT        |
| GET    | `/api/posts`                           | No             | List all posts            |
| GET    | `/api/posts/:id`                       | No             | Get one post + comments   |
| POST   | `/api/posts`                           | Yes            | Create a post              |
| PUT    | `/api/posts/:id`                       | Yes (owner)    | Edit a post                 |
| DELETE | `/api/posts/:id`                       | Yes (owner)    | Delete a post               |
| POST   | `/api/posts/:id/comments`              | Yes            | Add a comment               |
| DELETE | `/api/posts/:postId/comments/:commentId` | Yes (owner) | Delete a comment            |

Auth requests use header: `Authorization: Bearer <token>`

### Quick API test with curl
```bash
# Register
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","email":"alice@example.com","password":"password123"}'

# Use the returned token for authenticated requests
curl -X POST http://localhost:5000/api/posts \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"title":"Hello World","content":"My first post!"}'
```

## How to "submit" this project
- If submitting as a zip: zip the whole `blog-platform` folder (excluding `node_modules` and `blog.db`) and include this README.
- If submitting via Git:
  ```bash
  cd blog-platform
  git init
  git add .
  git commit -m "Full-stack blog platform with auth, posts, comments"
  git remote add origin <your-repo-url>
  git push -u origin main
  ```
  Add a `.gitignore` with: `node_modules/`, `.env`, `*.db`, `*.db-*`

## Notes / Possible Extensions
- Passwords are hashed with bcrypt; never stored in plain text.
- JWTs expire after 7 days by default (`JWT_EXPIRES_IN` in `.env`).
- To switch databases (e.g. to PostgreSQL) you'd only need to change `config/db.js`
  and the model files — routes stay the same.
- Ideas to extend: pagination, post categories/tags, image uploads, likes, search.

### MongoDB Atlas checklist (if using Atlas instead of local MongoDB)
- **Database Access:** the user in your connection string needs read/write permissions.
- **Network Access:** add your current IP (or `0.0.0.0/0` for "allow from anywhere" — fine for
  learning/dev, not for production) under Network Access → Add IP Address.
- **Database name:** the `/ecommerce` (or whatever name) right before the `?` in your URI is the
  database Mongoose will use — collections (`users`, `posts`, `comments`) are created automatically.

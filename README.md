# ByteBlog

A clean, server-rendered blogging platform for developers and curious minds. Create an account, publish posts with cover images, and like and comment on each other's writing.

**Live demo:** [http://56.228.91.213](http://56.228.91.213), deployed on AWS EC2

![ByteBlog home page](screenshots/home-page.png)

## Features

- **Accounts.** Sign up, sign in and log out, with sessions stored as a signed JWT in an HTTP-only cookie.
- **Secure passwords.** Passwords are salted and hashed before they are stored.
- **Write posts.** Publish a story with a title, body and optional cover image, with a live cover preview.
- **Magazine-style home.** The newest post is featured, with the rest arranged in a card grid.
- **Likes and comments.** Like or unlike any post and join the conversation in the comments.
- **View counter and reading time.** Every post shows how many times it has been read and how long it takes.
- **Profile page.** See your stories and total views, and upload a custom profile photo.
- **Protected routes.** Pages that need an account redirect to sign in, and missing pages show a friendly 404.
- **Responsive.** Designed for both desktop and mobile.

## Screenshots

### Landing page

What visitors see before they sign in.

![Landing page](screenshots/landing.png)

### Reading a post

Cover image, author, reading time, likes and comments.

![Post page](screenshots/post.png)

### Profile

Your stories, post count and total views.

![Profile page](screenshots/profile-page.png)

### Writing a post

![Write a post](screenshots/write.png)

### Sign up

![Sign up page](screenshots/signup.png)

### Mobile

![Mobile views](screenshots/mobile.png)

## How It Works

1. **Sign up.** The password is salted and hashed, and a signed token is set as a cookie.
2. **Browse.** Every request checks the cookie and attaches the signed-in user, if any.
3. **Write.** Posts are saved in MongoDB, and cover images are uploaded to the server.
4. **Engage.** Opening a post increments its view count; likes and comments are stored per post.

## Tech Stack

| Layer        | Technology                  |
|--------------|-----------------------------|
| Server       | Node.js, Express 5          |
| Database     | MongoDB with Mongoose       |
| Views        | EJS (server-side rendering) |
| Auth         | jsonwebtoken, cookie-parser |
| File uploads | Multer                      |
| Hosting      | AWS EC2                     |

## Getting Started

**Prerequisites:** Node.js 20+ and a running MongoDB instance.

```bash
git clone https://github.com/HumayunSaghir/ByteBlog.git
cd ByteBlog
npm install
```

Create a `.env` file in the project root:

```
MONGO_URL=mongodb://127.0.0.1:27017/byteblog
secret=replace_with_a_long_random_string
PORT=8000
```

Start the server:

```bash
npm run dev     # development, with auto-reload
npm start       # production
```

Then open [http://localhost:8000](http://localhost:8000).

| Variable    | Required | Description                                 |
|-------------|----------|---------------------------------------------|
| `MONGO_URL` | Yes      | MongoDB connection string                   |
| `secret`    | Yes      | Key used to sign and verify tokens          |
| `PORT`      | No       | Port the server listens on (default `8000`) |

## Run with Docker

The image is on Docker Hub: [humayunsaghir/byteblog](https://hub.docker.com/r/humayunsaghir/byteblog) (Intel/AMD and ARM).

```bash
echo "secret=$(openssl rand -hex 32)" > .env   # token signing key
docker compose up -d                           # ByteBlog + its own MongoDB
```

Then open http://localhost:8000. Uploaded images and the database are kept in Docker volumes; `docker compose down -v` removes them.

To run only the app against an existing database:

```bash
docker run -p 8000:8000 -e MONGO_URL="mongodb://<host>:27017/byteblog" -e secret="<long random string>" humayunsaghir/byteblog
```

## Routes

| Method | Path                       | Auth | Description                  |
|--------|----------------------------|------|------------------------------|
| GET    | `/`                        |      | Home feed                    |
| GET    | `/user/signup`             |      | Sign-up form                 |
| POST   | `/user/signup`             |      | Create an account            |
| GET    | `/user/signin`             |      | Sign-in form                 |
| POST   | `/user/signin`             |      | Sign in                      |
| GET    | `/user/logout`             |      | Log out                      |
| GET    | `/user/profile`            | Yes  | Profile and your posts       |
| GET    | `/user/changeProfileImage` | Yes  | Profile photo form           |
| POST   | `/user/changeProfileImage` | Yes  | Upload a new profile photo   |
| GET    | `/blog/addBlog`            | Yes  | New post form                |
| POST   | `/blog/addBlog`            | Yes  | Publish a post               |
| GET    | `/blog/showBlog/:id`       | Yes  | Read a post                  |
| POST   | `/blog/addComment/:id`     | Yes  | Comment on a post            |
| GET    | `/blog/like/:blogId`       | Yes  | Like or unlike a post        |

## Project Structure

```
ByteBlog/
├── app.js              Entry point
├── connection.js       MongoDB connection
├── controllers/        Request handlers for users, blogs and profile
├── middlewares/        Token check, login guard and request logger
├── models/             Users, blogs, comments and likes
├── routes/             Routers and upload configuration
├── services/           Token creation and verification
├── views/              EJS pages and shared partials
└── public/             Stylesheet, default avatar and uploaded images
```

## Author

**Humayun Saghir**
- GitHub: [@HumayunSaghir](https://github.com/HumayunSaghir)

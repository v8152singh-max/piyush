# Blogify

Blogify is a Node.js blogging application built with Express, MongoDB, EJS, and Multer.

## Features

- Create and sign in to user accounts
- Publish blog posts with cover images
- Browse and read blog posts
- Add comments to posts
- Secure authenticated actions with JWT cookies

## Requirements

- Node.js 16 or later
- A MongoDB database

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root:

   ```env
   MONGO_URL=mongodb://127.0.0.1:27017/blogify
   JWT_SECRET=replace-with-a-long-random-secret
   PORT=8000
   ```

3. Start the application:

   ```bash
   npm start
   ```

4. Open `http://localhost:8000` in a browser.

For development with automatic restarts, run `npm run dev`.

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `MONGO_URL` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret used to sign and verify authentication tokens |
| `PORT` | No | HTTP server port (defaults to `8000`) |

## Project Structure

```text
app.js                  Express application entry point
middlewares/           Authentication middleware
models/                MongoDB schemas
public/                Static files and uploaded cover images
routes/                User and blog routes
services/              Authentication token service
views/                 EJS templates
```

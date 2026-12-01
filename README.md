# Lab 8 – Mini Twitter API

A Node.js and Express backend for users, posts, likes, and comments. Data is stored in memory and resets when the server restarts.

## Run locally

Use Node.js 18 or later. Run `npm ci` and then `npm start` from the project directory. The API listens at `http://localhost:3000`.

## API Documentation

Send `Content-Type: application/json` when supplying a JSON body. Path parameters `:id` and `:commentId` are numeric. For nested routes, `:id` is the post ID.

| Method | Path | Example JSON body | Success response |
| --- | --- | --- | --- |
| GET | `/users` | — | 200, array of users |
| POST | `/users` | `{"name":"Test User"}` | 201, created user |
| GET | `/users/:id` | — | 200, matching user |
| GET | `/posts` | — | 200, array of posts |
| POST | `/posts` | `{"title":"First post","content":"Hello"}` | 201, created post |
| GET | `/posts/:id` | — | 200, matching post |
| PUT | `/posts/:id` | `{"title":"Edited post","content":"Updated"}` | 200, updated post |
| DELETE | `/posts/:id` | — | 204, empty body |
| POST | `/posts/:id/like` | — | 200, such as `{"likes":1}` |
| DELETE | `/posts/:id/like` | — | 200, updated like count with a minimum of zero |
| GET | `/posts/:id/comments` | — | 200, array of comments |
| POST | `/posts/:id/comments` | `{"content":"Nice post!"}` | 201, created comment |
| DELETE | `/posts/:id/comments/:commentId` | — | 204, empty body |

### Response examples

- User: `{"id":1,"name":"Test User"}`
- Post: `{"id":1,"title":"First post","content":"Hello","likes":0,"comments":[]}`
- Comment: `{"id":1,"content":"Nice post!"}`

Missing required fields return HTTP 400 with a JSON `message`. A user, post, or comment that cannot be found returns HTTP 404 with a JSON `message`.

## Testing

Start the server with empty data, then run `node test-api.js` in a second terminal. A successful run reports `18 passed, 0 failed`.

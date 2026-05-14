# Comment Server

Backend service for realtime component comments.

## Run

```sh
npm install
npm run dev
```

Set `DATABASE_URL` and `PROJECT_TOKEN`:

- `PROJECT_TOKEN` is the only accepted auth token.

Clients send the project token as `Authorization: Bearer <token>` for REST requests
and as `auth.token` for Socket.IO.

## Render

Set `DATABASE_URL`, `PROJECT_TOKEN`, and `CORS_ORIGIN` in Render. Render
provides `PORT`, so do not set it manually.

## API

- `GET /api/comments?projectId=...&componentId=...`
- `POST /api/comments`
- `PATCH /api/comments/:id/resolve`
- `PATCH /api/comments/:id/restore`

## Socket.IO events

Client to server:

- `comment:subscribe`
- `comment:create`
- `comment:resolve`
- `comment:restore`
- `comments:sync`

Server to client:

- `comments:initial`
- `comment:created`
- `comment:resolved`
- `comment:restored`
- `comment:deleted`

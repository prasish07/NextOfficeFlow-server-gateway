# NextOfficeFlow — API Gateway

## What This Service Does
A **thin reverse proxy** that sits in front of all backend services.
The frontend talks only to this gateway — it routes requests to the correct microservice.

- Runs on: **port 5000** (dev)
- Library: `fast-gateway` (lightweight proxy)

---

## System Architecture

```
Frontend (3000)
       │
       ▼ all requests go here
  THIS GATEWAY (5000)
       │
       ├── /api/v1/announcement/*  ──→  Announcement Service (5001)
       └── /api/v1/*               ──→  Main Server (5002)
```

---

## Tech Stack

| Layer | Library |
|---|---|
| Proxy | fast-gateway 3 |
| Language | TypeScript → compiled to `dist/` |
| Config | dotenv |
| Start | `npm start` → concurrently runs `tsc -w` + `nodemon dist/app.js` |

---

## Folder & File Map

```
src/
└── app.ts        # THE ENTIRE GATEWAY — only file that matters
                  # Loads .env, creates gateway with 2 routes, starts server
```

This service is intentionally minimal. There is no controllers/, routes/, models/, etc.

---

## How It Works (`src/app.ts`)

```typescript
const server = gateway({
  routes: [
    {
      prefix: "/api/v1/announcement",
      target: process.env.SERVER_ANNOUNCEMENT_URL ?? "http://localhost:5001",
    },
    {
      prefix: "/api/v1",
      target: process.env.SERVER_URL ?? "http://localhost:5002",
    },
  ],
});

server.start(gatewayPort);
```

**Route matching is prefix-based, first match wins.**
So `/api/v1/announcement` MUST come before `/api/v1` or announcements would be
routed to the main server instead.

---

## Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `5000` | Gateway listen port |
| `SERVER_ANNOUNCEMENT_URL` | `http://localhost:5001` | Announcement service address |
| `SERVER_URL` | `http://localhost:5002` | Main server address |

---

## What the Gateway Does NOT Do (Gaps)

| Feature | Status |
|---|---|
| Rate limiting | ❌ Not implemented |
| Authentication at gateway level | ❌ Each service validates tokens independently |
| Request logging | ❌ No structured logging |
| Health checks | ❌ No `/health` endpoint |
| Circuit breaking | ❌ No fallback if a service is down |
| Load balancing | ❌ Single target per route |

These are acceptable for a college project but important to know for production.

---

## Known Issues
See `.claude/wisdom/` for full tracked issue list.
Quick summary:
- No rate limiting (brute force on auth routes possible end-to-end)
- No request logging
- No health check endpoint
- If main server or announcement server is down, gateway gives no fallback response

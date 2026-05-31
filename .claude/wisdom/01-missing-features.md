# Missing Features — NextOfficeFlow Gateway

The gateway is very minimal. These are features that should be added before production.

---

## MIS-001: No rate limiting
**Status:** [PENDING]
**File:** `src/app.ts`
**Severity:** 🟠 High

### What Was Bad
The gateway does not apply any rate limiting. Every request passes straight through
to the backend services. Brute force attacks on login, PIN verification, and password
reset are only limited by the backend server's ability to handle load.

### How To Fix
Apply rate limiting at the gateway level so it protects all services:
```bash
npm install express-rate-limit
```
But `fast-gateway` isn't Express — use its built-in hooks or switch to
Express + `http-proxy-middleware`:

```typescript
// Option A: Using fast-gateway hooks
const server = gateway({
  routes: [
    {
      prefix: "/api/v1/announcement",
      target: ...,
      hooks: {
        onRequest: rateLimitHook,  // fast-gateway supports hooks
      },
    },
  ],
});

// Option B: Add a simple in-memory counter
```

---

## MIS-002: No request logging
**Status:** [PENDING]
**File:** `src/app.ts`
**Severity:** 🟠 High

### What Was Bad
No logs means no way to see what requests are coming in, debug slow responses,
or track errors in production.

### How To Fix
```bash
npm install morgan
```
```typescript
import morgan from "morgan";
// fast-gateway doesn't use Express middleware directly
// but you can add logging in the onRequest hook:
hooks: {
  onRequest: (req, res, next) => {
    console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
    next();
  }
}
```

---

## MIS-003: No health check endpoint
**Status:** [PENDING]
**File:** `src/app.ts`
**Severity:** 🟡 Low

### What Was Bad
There's no `/health` endpoint. Deployment platforms (Render, Railway, etc.) and
container orchestration (Kubernetes) use health checks to know if a service is up.

### How To Fix
```typescript
const server = gateway({
  routes: [
    {
      prefix: "/health",
      target: "http://localhost:5000",  // handle locally
      // or handle inline with fast-gateway's local route support
    },
    // ... other routes
  ],
});
```
Or use fast-gateway's local route handler (not proxy):
```typescript
{
  prefix: "/health",
  prefixRewrite: "",
  target: null,
  hooks: {
    onRequest: (req, res) => {
      res.setHeader("Content-Type", "application/json");
      res.end(JSON.stringify({ status: "ok", timestamp: new Date() }));
    }
  }
}
```

---

## MIS-004: No circuit breaker
**Status:** [WONTFIX] for college project
**Severity:** 🟡 Low (important for production)

### What Was Bad
If the main server or announcement server crashes, requests to the gateway hang
indefinitely (until a timeout) because there's no fallback or circuit breaker.

### How To Fix (production)
Use `opossum` circuit breaker library or configure `fast-gateway` timeout settings:
```typescript
routes: [
  {
    prefix: "/api/v1",
    target: process.env.SERVER_URL,
    timeout: 5000,  // fast-gateway supports timeout option
  }
]
```

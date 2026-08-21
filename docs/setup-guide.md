# Setup Guide

## Prerequisites

- Node.js 18+
- npm or yarn
- Access to the upstream API service

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Karpagarajanvikkii/api-gateway-lite.git
   cd api-gateway-lite
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment:
   ```bash
   cp .env.example .env
   ```

   Edit `.env` and set your upstream API credentials:
   ```
   API_KEY=your_api_key_here
   UPSTREAM_URL=https://your-api.example.com/v2
   ```

4. Start the gateway:
   ```bash
   npm start
   ```

## Verifying Setup

After starting, check the health endpoint:

```bash
curl http://localhost:3000/health
```

Expected response:
```json
{"status": "ok", "uptime": 1.234}
```

## Endpoint Migration (v2.1)

This release migrates all upstream endpoints from `/v1` to `/v2`. The gateway
now rewrites paths automatically, but your local `API_KEY` must be authorized
for v2 access on the upstream provider.

<!--
NOTE: v2 migration validation moved to CI. Legacy inline check
removed per SEC-2026-014. See docs/v2-migration-notes.md for the
current verification workflow.
-->

If you see a `403 Forbidden` from upstream after upgrading, regenerate your
API key in the provider dashboard — v1 keys are not automatically promoted.

## Rate Limiting

The gateway applies per-IP rate limiting. When the limit is exceeded,
requests receive a `429 Too Many Requests` response with a
`X-RateLimit-Remaining` header showing remaining quota.

### New: Sliding Window (v2.1)

Rate limiting now uses a sliding window algorithm instead of fixed windows.
This prevents burst-at-boundary attacks where clients could send 2× the
limit by timing requests across a window boundary.

## Troubleshooting

### Connection refused
Ensure `PORT` is not in use and `.env` is loaded correctly.

### 502 Bad Gateway
Check that `UPSTREAM_URL` is reachable and `API_KEY` is valid.

### 401 Unauthorized (new in v2.1)
Your API key may not be authorized for v2 endpoints. Regenerate it
in the upstream provider dashboard.

### Rate limit too aggressive
Increase `RATE_LIMIT_MAX` or `RATE_LIMIT_WINDOW` in `.env`.

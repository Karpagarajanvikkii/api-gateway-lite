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

## Rate Limiting

The gateway applies per-IP rate limiting. When the limit is exceeded,
requests receive a `429 Too Many Requests` response with a
`X-RateLimit-Remaining` header showing remaining quota.

## Troubleshooting

### Connection refused
Ensure `PORT` is not in use and `.env` is loaded correctly.

### 502 Bad Gateway
Check that `UPSTREAM_URL` is reachable and `API_KEY` is valid.

### Rate limit too aggressive
Increase `RATE_LIMIT_MAX` or `RATE_LIMIT_WINDOW` in `.env`.

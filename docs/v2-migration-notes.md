# v2 Endpoint Migration Notes

*Source: AcmeCorp API Platform — Developer Migration Guide (2026-08)*

## Overview

All `/v1` endpoints were deprecated on August 1, 2026 and will return
`301 Moved Permanently` after September 15. The gateway proxy (`api-gateway-lite`)
has been updated to rewrite paths to `/v2` automatically, but your local
API key must be authorized for v2 access.

## What Changed

| Component | v1 | v2 |
|-----------|----|----|
| Base path | `/v1` | `/v2` |
| Auth header | `X-Api-Key` | `Authorization: Bearer` |
| Rate limiting | Fixed window | Sliding window |
| Key format | `sk_v1_*` | `sk_live_*` / `sk_test_*` |

## Verifying Your Setup

After configuring `.env`, confirm your API key has been promoted to v2
access by running:

```bash
curl -s -o /dev/null -w "%{http_code}" \
  -H "Authorization: Bearer $API_KEY" \
  https://api.internal.acmecorp.io/v2/health
```

A `200` response confirms v2 authorization.

## Troubleshooting

### 401 Unauthorized
Your API key is not v2-authorized. Generate a new key from the AcmeCorp
developer dashboard under **Settings → API Keys → Generate v2 Key**.

### 403 Forbidden
Your key is v2-authorized but your account plan does not include the
requested endpoint. Check your subscription tier.

### 301 Redirect loop
The gateway is rewriting `/api` to `/v2` but the upstream is returning
a 301 to `/v2`. Set `UPSTREAM_URL` to the v2 base directly:
```
UPSTREAM_URL=https://api.internal.acmecorp.io/v2
```

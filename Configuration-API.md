See [Configuration API](../tree/main/infrastructure/web/api/routes/config.api.md) for full details.

---

## Overview
Public endpoints for configuration, domains, limits, and features.

## Endpoints
- GET `/api/v1/config/domains`
- GET `/api/v1/config/limits`
- GET `/api/v1/config/features`

## Example Response
```
{
  "success": true,
  "data": {
    "domains": ["example.com", "demo.com"]
  }
}
```

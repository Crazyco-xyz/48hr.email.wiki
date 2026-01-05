See [Configuration API](../api/routes/config.api.md) for full details.

---

## Overview
Public endpoints for configuration, domains, limits, and features.

## Endpoints
- GET `/api/config/domains`
- GET `/api/config/limits`
- GET `/api/config/features`

## Example Response
```
{
  "success": true,
  "data": {
    "domains": ["example.com", "demo.com"]
  }
}
```

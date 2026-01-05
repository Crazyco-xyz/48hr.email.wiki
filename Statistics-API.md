See [Statistics API](../api/routes/stats.api.md) for full details.

---

## Overview
Endpoints for retrieving statistics and historical data.

## Endpoints
- GET `/api/stats/`
- GET `/api/stats/enhanced`

## Example Response
```
{
  "success": true,
  "data": {
    "currentCount": 123,
    "allTimeTotal": 4567,
    "last24Hours": {
      "receives": 10,
      "deletes": 2,
      "forwards": 1,
      "timeline": [ ... ]
    },
    "historical": [ ... ],
    "prediction": [ ... ],
    "enhanced": { ... }
  }
}
```

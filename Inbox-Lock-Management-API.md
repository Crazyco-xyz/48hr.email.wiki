See [Inbox Lock Management API](../tree/main/infrastructure/web/api/routes/locks.api.md) for full details.

---

## Overview
APIs for managing locked inboxes for users. All responses include a `templateContext` for UI integration.

## Endpoints
- GET `/api/v1/locks/`
- POST `/api/v1/locks/`
- DELETE `/api/v1/locks/:address`
- GET `/api/v1/locks/:address/status`

## Example Response
```
{
  "success": true,
  "data": ["user1@example.com", "user2@example.com"],
  "count": 2,
  "total": 2,
  "templateContext": {
    "userId": "abc123",
    "config": { "maxLockedInboxes": 3 }
  }
}
```

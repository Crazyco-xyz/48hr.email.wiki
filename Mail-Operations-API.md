See [Mail Operations API](../tree/main/infrastructure/web/api/routes/mail.api.md) for full details.

---

## Overview
Endpoints for deleting emails and forwarding mail.

## Endpoints
- DELETE `/api/v1/mail/inbox/:address/:uid`
- DELETE `/api/v1/mail/inbox/:address`
- POST `/api/v1/mail/forward`
- POST `/api/v1/mail/forward-all`

## Example Response
```
{
  "success": true,
  "data": {
    "message": "Email deleted successfully"
  }
}
```

See [Mail Operations API](../api/routes/mail.api.md) for full details.

---

## Overview
Endpoints for deleting emails and forwarding mail.

## Endpoints
- DELETE `/api/mail/inbox/:address/:uid`
- DELETE `/api/mail/inbox/:address`
- POST `/api/mail/forward`
- POST `/api/mail/forward-all`

## Example Response
```
{
  "success": true,
  "data": {
    "message": "Email deleted successfully"
  }
}
```

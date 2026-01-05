See [Account Management API](../api/routes/account.api.md) for full details.

---

## Overview
Manage user accounts, forwarding emails, locked inboxes, and API tokens.

## Endpoints
- GET `/api/account/`
- POST `/api/account/verify-email`
- DELETE `/api/account/verify-email/:id`
- POST `/api/account/change-password`
- DELETE `/api/account/`
- GET `/api/account/token`
- POST `/api/account/token`
- DELETE `/api/account/token`

## Example Response
```
{
  "success": true,
  "data": {
    "userId": "abc123",
    "username": "user1",
    "createdAt": "2026-01-01T00:00:00Z",
    "lastLogin": "2026-01-05T12:00:00Z",
    "verifiedEmails": ["forward@example.com"],
    "lockedInboxes": ["inbox1@example.com"],
    "apiToken": {
      "hasToken": true,
      "createdAt": "2026-01-01T00:00:00Z",
      "lastUsed": "2026-01-05T12:00:00Z"
    }
  }
}
```

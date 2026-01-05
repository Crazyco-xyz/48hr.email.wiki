See [Authentication API](../api/routes/auth.api.md) for full details.

---

## Overview
User registration, login, logout, and session management.

## Endpoints
- POST `/api/auth/register`
- POST `/api/auth/login`
- POST `/api/auth/logout`
- GET `/api/auth/session`

## Example Response
```
{
  "success": true,
  "data": {
    "userId": "abc123",
    "username": "user1",
    "message": "Registration successful"
  }
}
```

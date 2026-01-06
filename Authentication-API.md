See [Authentication API](../tree/main/infrastructure/web/api/routes/auth.api.md) for full details.

---

## Overview
User registration, login, logout, and session management.

## Endpoints
- POST `/api/v1/auth/register`
- POST `/api/v1/auth/login`
- POST `/api/v1/auth/logout`
- GET `/api/v1/auth/session`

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

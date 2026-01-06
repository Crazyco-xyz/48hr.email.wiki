See [Inbox & Mail Retrieval API](../tree/main/infrastructure/web/api/routes/inbox.api.md) for full details.

---

## Overview
Endpoints for listing emails, retrieving full/raw emails, and downloading attachments.

## Endpoints
- GET `/api/v1/inbox/:address`
- GET `/api/v1/inbox/:address/:uid`
- GET `/api/v1/inbox/:address/:uid/raw`
- GET `/api/v1/inbox/:address/:uid/attachment/:checksum`

## Example Response
```
{
  "success": true,
  "data": {
    "uid": 123,
    "to": "user@example.com",
    "from": "sender@example.com",
    "date": "2026-01-05T12:00:00Z",
    "subject": "Hello",
    "text": "Plain text body",
    "html": "<p>Hello</p>",
    "attachments": [
      {
        "filename": "file.txt",
        "contentType": "text/plain",
        "size": 1024,
        "checksum": "abc123"
      }
    ]
  }
}
```

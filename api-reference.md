# Devin API Reference

---

## Overview

Devin can be interacted with through:
- Web interface (primary)
- API endpoints (for integrations)
- CLI tools (where available)

---

## Authentication

### API Keys
- Obtain API key from account settings
- Use Bearer token authentication
- Rotate keys periodically

### Example Header
```
Authorization: Bearer YOUR_API_KEY
```

---

## Session Management

### Create Session
```
POST /api/sessions
```

**Request Body**:
```json
{
  "prompt": "Create a REST API endpoint for user registration",
  "context": {
    "repository": "github.com/org/repo",
    "branch": "main"
  },
  "settings": {
    "auto_checkpoint": true,
    "timeout_minutes": 60
  }
}
```

**Response**:
```json
{
  "session_id": "sess_abc123",
  "status": "running",
  "created_at": "2026-05-08T02:00:00Z"
}
```

---

### Get Session Status
```
GET /api/sessions/{session_id}
```

**Response**:
```json
{
  "session_id": "sess_abc123",
  "status": "completed",
  "progress": 100,
  "artifacts": [
    {
      "type": "file",
      "path": "src/routes/users.js",
      "action": "created"
    }
  ],
  "duration_seconds": 342
}
```

---

### List Sessions
```
GET /api/sessions
```

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Filter by status: running, completed, failed |
| limit | int | Max results to return |
| offset | int | Pagination offset |

---

### Cancel Session
```
DELETE /api/sessions/{session_id}
```

---

## Checkpoints

### Create Checkpoint
```
POST /api/sessions/{session_id}/checkpoints
```

**Request Body**:
```json
{
  "name": "Before refactoring",
  "description": "Feature complete, tests passing"
}
```

---

### Restore Checkpoint
```
POST /api/checkpoints/{checkpoint_id}/restore
```

---

## Artifacts

### List Artifacts
```
GET /api/sessions/{session_id}/artifacts
```

### Get Artifact Content
```
GET /api/artifacts/{artifact_id}
```

---

## Webhooks

### Configure Webhook
```
POST /api/webhooks
```

**Request Body**:
```json
{
  "url": "https://your-server.com/webhook",
  "events": ["session.completed", "session.failed", "checkpoint.created"],
  "secret": "your_webhook_secret"
}
```

### Event Types
| Event | Description |
|-------|-------------|
| session.started | Session began execution |
| session.completed | Session finished successfully |
| session.failed | Session encountered an error |
| checkpoint.created | Checkpoint was created |
| artifact.created | New artifact was produced |

### Webhook Payload
```json
{
  "event": "session.completed",
  "session_id": "sess_abc123",
  "timestamp": "2026-05-08T02:05:42Z",
  "data": {
    "duration_seconds": 342,
    "artifacts_count": 5
  }
}
```

---

## Rate Limits

| Tier | Sessions/Hour | Concurrent Sessions |
|------|---------------|---------------------|
| Free | 10 | 1 |
| Pro | 100 | 3 |
| Enterprise | Unlimited | 10+ |

---

## Error Codes

| Code | Description |
|------|-------------|
| 400 | Bad request - invalid parameters |
| 401 | Unauthorized - invalid or missing API key |
| 403 | Forbidden - insufficient permissions |
| 404 | Not found - session or resource doesn't exist |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
| 503 | Service temporarily unavailable |

---

## SDK Examples

### Python
```python
from devin import DevinClient

client = DevinClient(api_key="your_api_key")

session = client.create_session(
    prompt="Add input validation to the user registration form",
    repository="github.com/org/repo"
)

status = client.wait_for_completion(session.id)
print(f"Session completed: {status.artifacts}")
```

### JavaScript
```javascript
import { DevinClient } from '@cognition/devin-sdk';

const client = new DevinClient({ apiKey: 'your_api_key' });

const session = await client.createSession({
  prompt: 'Refactor the authentication module',
  repository: 'github.com/org/repo'
});

const result = await client.waitForCompletion(session.id);
console.log('Artifacts:', result.artifacts);
```

---

_Note: API details may vary. Refer to official documentation for current specifications._

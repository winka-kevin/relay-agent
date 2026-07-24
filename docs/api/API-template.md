# API Reference

## Overview
This document describes the public API endpoints, data models, and authentication.

## Authentication
[Document your authentication method - API keys, JWT, OAuth, etc.]

## Endpoints

### Base URL
```
[API_BASE_URL]
```

### Example Endpoint
```
GET /resource/{id}
```

**Description:** Retrieve a single resource

**Parameters:**
- `id` (path, required): Resource identifier

**Response:**
```json
{
  "id": "123",
  "name": "Example",
  "created_at": "2024-01-01T00:00:00Z"
}
```

**Status Codes:**
- `200 OK` — Resource found
- `404 Not Found` — Resource does not exist
- `401 Unauthorized` — Authentication required

## Error Handling
[Document error response format and common error codes]

## Rate Limiting
[Document rate limit policies if applicable]

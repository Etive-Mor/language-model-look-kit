# API — BookStore.API

## Overview

BookStore.API exposes a versioned JSON REST API under the base path `/api/v1/`. All endpoints require a JWT bearer token unless marked **public**. Responses follow [RFC 7807](https://tools.ietf.org/html/rfc7807) for errors.

---

## Authentication

### Obtaining a Token

```
POST /api/v1/auth/login
```

**Request body:**
```json
{
  "email": "user@example.com",
  "password": "correct-horse-battery-staple"
}
```

**Response (200):**
```json
{
  "accessToken": "eyJhbGci...",
  "refreshToken": "dGhpcyBpcyBhIHJhbmRvbSB0b2tlbg==",
  "expiresAt": "2024-06-01T12:00:00Z"
}
```

Include the access token in subsequent requests:
```
Authorization: Bearer eyJhbGci...
```

### Refreshing a Token

```
POST /api/v1/auth/refresh
```

**Request body:**
```json
{
  "refreshToken": "dGhpcyBpcyBhIHJhbmRvbSB0b2tlbg=="
}
```

Returns a new `accessToken` and `refreshToken` pair. The old refresh token is immediately invalidated.

---

## Resource Groups

### Books

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/books` | Public | List books (paginated, searchable) |
| GET | `/api/v1/books/{id}` | Public | Get a single book |
| POST | `/api/v1/books` | Staff | Create a book |
| PUT | `/api/v1/books/{id}` | Staff | Update a book |
| DELETE | `/api/v1/books/{id}` | Admin | Delete a book |

**List books — query parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `q` | string | — | Full-text search on title |
| `authorId` | uuid | — | Filter by author |
| `page` | int | 1 | Page number (1-based) |
| `pageSize` | int | 20 | Items per page (max 100) |

**Example:**
```bash
curl https://localhost:5001/api/v1/books?q=tolkien&page=1&pageSize=10
```

---

### Authors

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/authors` | Public | List authors |
| GET | `/api/v1/authors/{id}` | Public | Get a single author |
| POST | `/api/v1/authors` | Staff | Create an author |
| PUT | `/api/v1/authors/{id}` | Staff | Update an author |
| DELETE | `/api/v1/authors/{id}` | Admin | Delete an author |

---

### Orders

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/orders` | Authenticated | List the caller's orders |
| GET | `/api/v1/orders/{id}` | Authenticated | Get a single order (owner or Staff/Admin) |
| POST | `/api/v1/orders` | Authenticated | Place an order |
| PATCH | `/api/v1/orders/{id}/status` | Staff | Update order status |
| DELETE | `/api/v1/orders/{id}` | Admin | Cancel an order |

**Place an order — request body:**
```json
{
  "lines": [
    { "bookId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "quantity": 2 },
    { "bookId": "7cb9e213-1234-4abc-9876-abcdef012345", "quantity": 1 }
  ]
}
```

---

### Files

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/files` | Authenticated | Upload a file |
| GET | `/api/v1/files/{id}` | Authenticated (owner or Staff) | Download a file |
| DELETE | `/api/v1/files/{id}` | Authenticated (owner or Admin) | Delete a file |

**Upload a file:**
```bash
curl -X POST https://localhost:5001/api/v1/files \
  -H "Authorization: Bearer <token>" \
  -F "file=@cover.jpg"
```

**Response (201):**
```json
{
  "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "originalFilename": "cover.jpg",
  "mimeType": "image/jpeg",
  "sizeBytes": 204800,
  "uploadedAt": "2024-06-01T11:30:00Z"
}
```

> **Note:** File downloads are restricted to the authenticated user who uploaded the file, plus Staff and Admin users. An unauthenticated request to `/api/v1/files/{id}` returns HTTP 401.

---

## Pagination

All list endpoints return a consistent paginated envelope:

```json
{
  "items": [ ... ],
  "page": 1,
  "pageSize": 20,
  "totalItems": 143,
  "totalPages": 8
}
```

---

## Error Responses

All errors follow RFC 7807:

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Not Found",
  "status": 404,
  "detail": "Book with ID '3fa85f64...' was not found.",
  "traceId": "00-abc123-def456-00"
}
```

**Note:** `detail` contains a human-readable message from the domain exception. It does not include internal exception messages, stack traces, or implementation details. See `security.md` for the information disclosure risk of including raw `ex.Message` in responses.

---

## Versioning

The API is versioned via the URL path (`/api/v1/`). Breaking changes require a new version. Non-breaking additions (new optional fields, new endpoints) may be added to an existing version with a changelog entry.

---

## Rate Limiting

Authentication endpoints (`/auth/login`, `/auth/refresh`) are rate-limited to 10 requests per minute per IP. All other endpoints are limited to 300 requests per minute per authenticated user. Exceeded limits return HTTP 429 with a `Retry-After` header.

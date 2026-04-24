# Authentication

## Overview

The authentication module handles user registration, login, token refresh, and logout. It uses JWT access tokens (short-lived, stateless) and refresh tokens (long-lived, stored hashed in the database). All protected endpoints require a valid Bearer token in the `Authorization` header.

**Roles:** `user` | `moderator` | `admin`

**Token TTL:** Access token — 30 minutes. Refresh token — 7 days.

---

## Authentication Flow

1. **Register** — create account, receive user details
2. **Login** — authenticate, receive access token + refresh token
3. **Use protected endpoints** — send `Authorization: Bearer <access_token>` on every request
4. **Refresh** — exchange refresh token for a new access token when it expires
5. **Logout** — revoke refresh token, ending the session

---

## Endpoints

### POST /api/v1/auth/register — Register

**Authentication:** Not required

**Request Body:**

```json
{
  "email": "user@example.com",
  "username": "john_doe",
  "password": "securepass123",
  "full_name": "John Doe"
}
```

**Validation rules:**
- `username`: 3–50 characters, letters/numbers/underscores only
- `password`: minimum 8 characters
- `email`: must be a valid email address

**Success Response (201):**

```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": "a1b2c3d4-...",
    "email": "user@example.com",
    "username": "john_doe"
  }
}
```

**Failure — duplicate email (409):**

```json
{
  "success": false,
  "message": "Email already registered",
  "data": null
}
```

---

### POST /api/v1/auth/login — Login

**Authentication:** Not required

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "securepass123"
}
```

**Success Response (200):**

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer"
  }
}
```

**Failure — invalid credentials (401):**

```json
{
  "success": false,
  "message": "Invalid credentials",
  "data": null
}
```

---

### POST /api/v1/auth/refresh — Refresh Token

**Authentication:** Not required (uses refresh token in body)

**Request Body:**

```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Success Response (200):**

```json
{
  "success": true,
  "message": "Token refreshed",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer"
  }
}
```

**Failure — expired or revoked token (401):**

```json
{
  "success": false,
  "message": "Invalid or expired refresh token",
  "data": null
}
```

---

### POST /api/v1/auth/logout — Logout

**Authentication:** Not required (uses refresh token in body)

**Request Body:**

```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Success Response (200):**

```json
{
  "success": true,
  "message": "Logged out successfully",
  "data": null
}
```

---

## Important Note

All protected endpoints require:

```
Authorization: Bearer <access_token>
```

Without this header, endpoints return:

```json
{
  "success": false,
  "message": "Invalid or expired token",
  "data": null
}
```

Role-restricted endpoints additionally return **403 Forbidden** if the authenticated user's role is insufficient.

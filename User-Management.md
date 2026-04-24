# User Management

## Overview

The user management module covers profile access, profile updates, and admin-level operations. Regular users can only access and modify their own profile. All administrative operations require the `admin` role.

**Roles:** `user` | `moderator` | `admin`

---

## Endpoints

### GET /api/v1/users/me — Get Own Profile

**Authentication:** Required

**Authorization:** Any authenticated user

**Success Response (200):**

```json
{
  "success": true,
  "message": "Profile Retrieved",
  "data": {
    "id": "a1b2c3d4-...",
    "email": "user@example.com",
    "username": "john_doe",
    "full_name": "John Doe",
    "role": "user",
    "is_active": true,
    "credibility_score": 12,
    "created_at": "2025-04-10T09:00:00Z"
  }
}
```

---

### PATCH /api/v1/users/me — Update Own Profile

**Authentication:** Required

**Authorization:** Any authenticated user

**Request Body (all fields optional):**

```json
{
  "full_name": "John Updated",
  "username": "john_updated"
}
```

**Success Response (200):**

```json
{
  "success": true,
  "message": "Profile Updated",
  "data": {
    "id": "a1b2c3d4-...",
    "username": "john_updated",
    "full_name": "John Updated",
    "role": "user",
    "credibility_score": 12
  }
}
```

**Failure — username taken (400):**

```json
{
  "success": false,
  "message": "Username already taken",
  "data": null
}
```

---

### GET /api/v1/users/ — List All Users

**Authentication:** Required

**Authorization:** Admin only

**Query Parameters:**

| Parameter   | Type    | Description                        |
|-------------|---------|------------------------------------|
| `page`      | integer | Page number (default: 1)           |
| `page_size` | integer | Items per page (default: 20)       |
| `role`      | string  | Filter by role: user/moderator/admin |
| `is_active` | boolean | Filter by active status            |

**Success Response (200):**

```json
{
  "success": true,
  "message": "Users retrieved",
  "data": {
    "items": [...],
    "total": 150,
    "page": 1,
    "page_size": 20
  }
}
```

---

### GET /api/v1/users/{user_id} — Get User by ID

**Authentication:** Required

**Authorization:** Admin only

**Success Response (200):**

```json
{
  "success": true,
  "message": "User Retrieved",
  "data": {
    "id": "a1b2c3d4-...",
    "email": "user@example.com",
    "username": "john_doe",
    "role": "user",
    "is_active": true,
    "credibility_score": 12,
    "created_at": "2025-04-10T09:00:00Z"
  }
}
```

**Failure — not found (404):**

```json
{
  "success": false,
  "message": "User not found",
  "data": null
}
```

---

### PATCH /api/v1/users/{user_id}/role — Update User Role

**Authentication:** Required

**Authorization:** Admin only

**Request Body:**

```json
{
  "role": "moderator"
}
```

Valid roles: `user` | `moderator` | `admin`

**Success Response (200):**

```json
{
  "success": true,
  "message": "User role updated to moderator",
  "data": {
    "id": "a1b2c3d4-...",
    "role": "moderator"
  }
}
```

---

### DELETE /api/v1/users/{user_id} — Deactivate User

**Authentication:** Required

**Authorization:** Admin only

**Description:** Soft-delete only — marks the account as inactive, does not remove from the database.

**Success Response (204):** No content

**Failure — not found (404):**

```json
{
  "success": false,
  "message": "User not found",
  "data": null
}
```

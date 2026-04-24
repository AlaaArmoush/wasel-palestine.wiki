# Checkpoints

## Overview

The checkpoints module manages physical checkpoint locations across the West Bank. It supports full CRUD operations for administrators, real-time status updates by moderators, and a complete history of every status change.

**Status values:** `open` | `closed` | `restricted` | `unknown`

---

## Endpoints

### GET /api/v1/checkpoints/ — List Checkpoints

**Authentication:** Not required

**Query Parameters:**

| Parameter   | Type    | Description                                  |
|-------------|---------|----------------------------------------------|
| `page`      | integer | Page number (default: 1)                     |
| `page_size` | integer | Items per page (default: 20)                 |
| `name`      | string  | Filter by name (Arabic or English, partial)  |
| `status`    | string  | Filter by status: open/closed/restricted/unknown |
| `is_active` | boolean | Filter by active state                       |

**Success Response (200):**

```json
{
  "success": true,
  "message": "Checkpoints Retrieved",
  "data": {
    "items": [
      {
        "id": "b2c3d4e5-...",
        "name": "Qalandiya Checkpoint",
        "name_ar": "حاجز قلنديا",
        "description": "Main northern crossing between Ramallah and Jerusalem",
        "latitude": 31.8583,
        "longitude": 35.2261,
        "current_status": "restricted",
        "is_active": true,
        "created_at": "2025-01-10T08:00:00Z",
        "updated_at": "2025-04-20T14:30:00Z"
      }
    ],
    "total": 42,
    "page": 1,
    "page_size": 20
  }
}
```

---

### GET /api/v1/checkpoints/{checkpoint_id} — Get Checkpoint

**Authentication:** Not required

**Success Response (200):**

```json
{
  "success": true,
  "message": "Checkpoint Retrieved",
  "data": {
    "id": "b2c3d4e5-...",
    "name": "Qalandiya Checkpoint",
    "name_ar": "حاجز قلنديا",
    "description": "Main northern crossing between Ramallah and Jerusalem",
    "latitude": 31.8583,
    "longitude": 35.2261,
    "current_status": "restricted",
    "is_active": true
  }
}
```

**Failure — not found (404):**

```json
{
  "success": false,
  "message": "Checkpoint not found",
  "data": null
}
```

---

### POST /api/v1/checkpoints/ — Create Checkpoint

**Authentication:** Required

**Authorization:** Admin only

**Request Body:**

```json
{
  "name": "Huwwara Checkpoint",
  "name_ar": "حاجز حوارة",
  "description": "Southern checkpoint on Route 60",
  "latitude": 32.1457,
  "longitude": 35.2664,
  "current_status": "open",
  "is_active": true
}
```

**Success Response (201):**

```json
{
  "success": true,
  "message": "Checkpoint Created",
  "data": {
    "id": "c3d4e5f6-...",
    "name": "Huwwara Checkpoint",
    "current_status": "open",
    "is_active": true
  }
}
```

---

### PATCH /api/v1/checkpoints/{checkpoint_id} — Update Checkpoint

**Authentication:** Required

**Authorization:** Admin only

**Request Body (all fields optional):**

```json
{
  "description": "Updated description",
  "is_active": false
}
```

**Success Response (200):**

```json
{
  "success": true,
  "message": "Checkpoint Updated",
  "data": { ... }
}
```

---

### PATCH /api/v1/checkpoints/{checkpoint_id}/status — Update Status

**Authentication:** Required

**Authorization:** Moderator or Admin

**Description:** Changes the operational status of a checkpoint. Every status change is automatically recorded in the checkpoint's status history.

**Request Body:**

```json
{
  "current_status": "closed",
  "reason": "Military activity reported in the area"
}
```

**Success Response (200):**

```json
{
  "success": true,
  "message": "Checkpoint Status Updated",
  "data": {
    "id": "b2c3d4e5-...",
    "current_status": "closed"
  }
}
```

---

### GET /api/v1/checkpoints/{id}/history — Get Status History

**Authentication:** Not required

**Description:** Returns the full ordered history of all status changes for a checkpoint, most recent first.

**Success Response (200):**

```json
{
  "success": true,
  "message": "Checkpoint History Retrieved",
  "data": {
    "items": [
      {
        "id": "d4e5f6g7-...",
        "checkpoint_id": "b2c3d4e5-...",
        "previous_status": "open",
        "new_status": "closed",
        "changed_by": "a1b2c3d4-...",
        "reason": "Military activity reported in the area",
        "changed_at": "2025-04-24T10:15:00Z"
      }
    ],
    "total": 8,
    "page": 1,
    "page_size": 20
  }
}
```

---

### DELETE /api/v1/checkpoints/{checkpoint_id} — Delete Checkpoint

**Authentication:** Required

**Authorization:** Admin only

**Success Response (200):**

```json
{
  "success": true,
  "message": "Checkpoint Deleted Successfully",
  "data": null
}
```

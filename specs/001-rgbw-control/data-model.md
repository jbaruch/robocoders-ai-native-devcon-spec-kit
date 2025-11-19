# Data Model: RGBW Control App

**Phase**: 1 - Design & Contracts  
**Date**: 2025-11-19  
**Purpose**: Define entities, fields, relationships, validation rules, and state transitions

---

## Entities

### 1. ColorRequest (Backend Record)

**Purpose**: Represents a color command sent from frontend to backend for forwarding to Shelly bulb.

**Fields**:

| Field | Type | Range/Format | Required | Description |
|-------|------|--------------|----------|-------------|
| `r` | `float` | `0.0 - 1.0` | Yes | Red component (normalized) |
| `g` | `float` | `0.0 - 1.0` | Yes | Green component (normalized) |
| `b` | `float` | `0.0 - 1.0` | Yes | Blue component (normalized) |
| `w` | `float` | `0.0 - 1.0` | Yes | White component (normalized, may be 0) |
| `source` | `String` | `"manual"` or `"auto"` | Yes | Originating mode |
| `timestamp` | `Instant` | ISO-8601 | Yes | When color was captured (frontend) |

**Validation Rules**:
- All RGBW values must be in `[0.0, 1.0]` range (400 Bad Request if violated)
- `source` must be exactly `"manual"` or `"auto"` (400 Bad Request otherwise)
- `timestamp` must be valid ISO-8601 format (400 Bad Request if malformed)

**Relationships**: None (no persistence, request-scoped only)

**State Transitions**: N/A (immutable record)

**Example (JSON)**:
```json
{
  "r": 0.8,
  "g": 0.3,
  "b": 0.1,
  "w": 0.0,
  "source": "manual",
  "timestamp": "2025-11-19T14:30:00Z"
}
```

---

### 2. ColorResponse (Backend Record)

**Purpose**: Represents the result of a color command attempt (success or error).

**Fields**:

| Field | Type | Range/Format | Required | Description |
|-------|------|--------------|----------|-------------|
| `success` | `boolean` | `true`/`false` | Yes | Whether bulb API call succeeded |
| `errorMessage` | `String` | Free text | No | Error details if `success=false` |
| `lastColor` | `ColorRequest` | Nested | No | Last successfully sent color (echo) |

**Validation Rules**:
- If `success=false`, `errorMessage` should be populated (frontend displays it)
- If `success=true`, `lastColor` should be populated (frontend caches it)

**Relationships**:
- Embeds `ColorRequest` when successful (one-to-one, request-scoped)

**State Transitions**: N/A (immutable record)

**Example (JSON - Success)**:
```json
{
  "success": true,
  "errorMessage": null,
  "lastColor": {
    "r": 0.8,
    "g": 0.3,
    "b": 0.1,
    "w": 0.0,
    "source": "manual",
    "timestamp": "2025-11-19T14:30:00Z"
  }
}
```

**Example (JSON - Error)**:
```json
{
  "success": false,
  "errorMessage": "Connection timeout to Shelly bulb at 192.168.1.50",
  "lastColor": null
}
```

---

### 3. CameraSelection (Frontend DTO)

**Purpose**: Represents a camera device detected by the browser for the camera dropdown.

**Fields**:

| Field | Type | Range/Format | Required | Description |
|-------|------|--------------|----------|-------------|
| `deviceId` | `string` | Unique ID | Yes | Browser-assigned device identifier |
| `label` | `string` | Free text | Yes | Human-readable camera name (e.g., "FaceTime HD") |
| `permissionStatus` | `string` | `"granted"`, `"denied"`, `"prompt"` | Yes | Current permission state |

**Validation Rules**:
- `deviceId` must be non-empty
- `permissionStatus` must be one of the three allowed values

**Relationships**: None (frontend-only, not sent to backend)

**State Transitions**:
1. **Prompt** → **Granted**: User accepts camera permission
2. **Prompt** → **Denied**: User rejects camera permission
3. **Denied** → **Granted**: User re-grants permission via browser settings (requires page refresh or re-enumeration)

**Example (JavaScript)**:
```javascript
{
  deviceId: "abc123def456",
  label: "FaceTime HD Camera",
  permissionStatus: "granted"
}
```

---

### 4. ShellyConfig (Backend Configuration)

**Purpose**: Centralized configuration for Shelly bulb connection parameters.

**Fields**:

| Field | Type | Range/Format | Required | Default | Description |
|-------|------|--------------|----------|---------|-------------|
| `baseUrl` | `String` | `http://{ip}` | Yes | - | Shelly bulb IP (e.g., `http://192.168.1.50`) |
| `connectTimeoutMs` | `int` | `> 0` | No | `3000` | Connection timeout (ms) |
| `readTimeoutMs` | `int` | `> 0` | No | `5000` | Read timeout (ms) |
| `retryAttempts` | `int` | `>= 0` | No | `0` | Number of retry attempts (0 = no retry) |

**Validation Rules**:
- `baseUrl` must start with `http://` or `https://`
- Timeouts must be positive integers
- `retryAttempts` must be non-negative

**Relationships**: Consumed by `ShellyBulbService` via `@ConfigurationProperties`

**State Transitions**: N/A (loaded from `application.properties` at startup)

**Example (application.properties)**:
```properties
shelly.base-url=http://192.168.1.50
shelly.connect-timeout-ms=3000
shelly.read-timeout-ms=5000
shelly.retry-attempts=0
```

---

## Entity Relationships Diagram

```text
Frontend                      Backend                       External
┌─────────────────┐          ┌──────────────────┐         ┌──────────────┐
│ CameraSelection │          │ ColorRequest     │         │ Shelly Bulb  │
│ (browser DTO)   │          │ (REST payload)   │────────▶│ HTTP API     │
└─────────────────┘          └──────────────────┘         └──────────────┘
                                       │                           │
                                       │ forwarded by              │ responds
                                       ▼                           ▼
                              ┌──────────────────┐         ┌──────────────┐
                              │ ShellyBulbService│◀────────│ HTTP Response│
                              │ (uses RestClient)│         │ (200/4xx/5xx)│
                              └──────────────────┘         └──────────────┘
                                       │ builds
                                       ▼
                              ┌──────────────────┐
                              │ ColorResponse    │
                              │ (REST response)  │────────▶ Frontend
                              └──────────────────┘

Configuration:
┌──────────────────┐
│ ShellyConfig     │
│ (@Configuration) │
└──────────────────┘
         │ injected into
         ▼
┌──────────────────┐
│ ShellyBulbService│
└──────────────────┘
```

**Key Points**:
- No persistence layer: all entities are request-scoped or configuration-scoped
- Frontend DTO (`CameraSelection`) never crosses network boundary
- Backend records (`ColorRequest`, `ColorResponse`) are the API contract
- `ShellyConfig` provides centralized configuration for bulb communication

---

## Validation Summary

| Entity | Frontend Validation | Backend Validation |
|--------|---------------------|-------------------|
| `ColorRequest` | Normalize RGB from 0-255 → 0.0-1.0 | Validate range, source, timestamp format |
| `ColorResponse` | Check `success` flag, display `errorMessage` | Construct with consistent error messaging |
| `CameraSelection` | Validate `deviceId` non-empty | N/A (frontend-only) |
| `ShellyConfig` | N/A | Validate URL format, positive timeouts |

**Frontend Responsibility**: Ensure valid color values before POST, handle response errors.  
**Backend Responsibility**: Validate all inputs, translate Shelly errors to user-friendly messages.

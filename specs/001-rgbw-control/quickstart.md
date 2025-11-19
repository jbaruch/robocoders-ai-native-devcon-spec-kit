# Quickstart: RGBW Control App

**Phase**: 1 - Design & Contracts  
**Date**: 2025-11-19  
**Purpose**: Minimal steps to build, run, and verify the RGBW Control App locally

---

## Prerequisites

- **Java 25** installed and available in `PATH` (`java -version` should show 25.x)
- **Maven 3.9+** installed (`mvn -version` should show 3.9+)
- **Shelly Duo GU10 RGBW bulb** on local network (note its IP address)
- **Modern browser**: Chrome, Firefox, or Safari (latest stable version)
- **Webcam** connected and accessible

---

## Quick Setup

### 1. Clone & Navigate

```bash
git clone <repository-url>
cd <repository-root>
git checkout 001-rgbw-control
```

### 2. Configure Bulb IP

Edit `backend/src/main/resources/application.properties`:

```properties
# Replace with your Shelly bulb's local IP
shelly.base-url=http://192.168.1.50
shelly.connect-timeout-ms=3000
shelly.read-timeout-ms=5000
```

### 3. Build & Run

```bash
cd backend
mvn clean package
mvn spring-boot:run
```

Server starts on `http://localhost:8080`

### 4. Open in Browser

Navigate to `http://localhost:8080` in Chrome, Firefox, or Safari.

**Expected**:
- Camera permission prompt appears
- After granting permission, camera dropdown populates
- Video preview shows live feed

---

## Manual Test Flow

### Test 1: Manual Color Send

1. Select a camera from dropdown
2. Observe live video preview
3. Color Thief extracts dominant color (displayed as swatch)
4. Click "Send Color" button
5. **Expected**: Bulb changes to the detected color within 2 seconds, success toast appears

### Test 2: Auto Mode

1. Toggle "Auto Mode" switch to ON
2. **Expected**: Color sends automatically every 3 seconds
3. "Last auto send" timestamp updates with each push
4. Toggle OFF to stop

### Test 3: Error Handling

1. Power off the Shelly bulb or disconnect it from network
2. Send a color (manual or auto)
3. **Expected**: Error banner appears with message "Connection timeout to Shelly bulb at X.X.X.X"
4. "Retry" button allows re-attempting the send

---

## API Verification

### Test POST /api/color

```bash
curl -X POST http://localhost:8080/api/color \
  -H "Content-Type: application/json" \
  -d '{
    "r": 0.8,
    "g": 0.3,
    "b": 0.1,
    "w": 0.0,
    "source": "manual",
    "timestamp": "2025-11-19T14:30:00Z"
  }'
```

**Expected Success Response**:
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

**Expected Error Response** (bulb unreachable):
```json
{
  "success": false,
  "errorMessage": "Connection timeout to Shelly bulb at 192.168.1.50",
  "lastColor": null
}
```

---

## Running Tests

### Backend Unit/Contract Tests

```bash
cd backend
mvn test
```

**Expected**: All JUnit tests pass, including:
- `VibeColorControllerTest`: Validates `/api/color` endpoint contract
- `ShellyBulbServiceTest`: Validates RestClient error handling with mocks

### Browser Integration Tests (Playwright)

```bash
cd backend
npx playwright install  # First time only
npx playwright test
```

**Expected**: Playwright runs tests across Chrome, Firefox, Safari:
- `manual-send.spec.js`: Verifies manual send <2s latency
- `auto-mode.spec.js`: Verifies 3±0.5s auto interval
- `error-handling.spec.js`: Verifies error banner on bulb failure

---

## Troubleshooting

### Camera Not Detected

- **Chrome**: Check `chrome://settings/content/camera` → Allow for localhost
- **Safari**: System Preferences → Security & Privacy → Camera → Enable for Safari
- **Firefox**: Prompt appears on first access; click "Allow"

### Bulb Not Responding

- Verify bulb IP with `ping <bulb-ip>`
- Check bulb is powered on and connected to same network
- Test bulb API directly: `curl http://<bulb-ip>/light/0?turn=on`

### Port 8080 In Use

Edit `backend/src/main/resources/application.properties`:
```properties
server.port=8081
```

Then access via `http://localhost:8081`

### Color Thief Not Loading

- Ensure internet connection (Color Thief loaded from CDN)
- Check browser console for CORS or network errors
- Fallback: Download Color Thief and serve locally (update `index.html` script tag)

---

## Next Steps

- Review [API Contract](./contracts/color-api.yaml) for detailed OpenAPI spec
- Review [Data Model](./data-model.md) for entity definitions
- Review [Implementation Plan](./plan.md) for architecture details
- Proceed to `/speckit.tasks` to generate detailed implementation tasks

---

## Demo Day Checklist

Before the 3-hour conference demo:

- [ ] Bulb IP configured in `application.properties`
- [ ] Backend running: `mvn spring-boot:run`
- [ ] Browser open to `http://localhost:8080`
- [ ] Camera permissions granted in all test browsers
- [ ] Manual send tested (bulb responds <2s)
- [ ] Auto mode tested (3-second interval stable)
- [ ] Error handling tested (bulb disconnect/retry works)
- [ ] 3-hour stability test passed (app runs without crashes)

**Estimated Setup Time**: 10 minutes  
**Demo Runtime**: 3 hours (auto mode continuously sending)

# Research & Decisions: RGBW Control App

**Phase**: 0 - Outline & Research  
**Date**: 2025-11-19  
**Purpose**: Resolve all NEEDS CLARIFICATION items from Technical Context and document technology choices

---

## Research Tasks Completed

### 1. Spring Boot RestClient Configuration

**Decision**: Use Spring Boot 3.5.6's built-in `RestClient` with `@Bean` configuration

**Rationale**:
- RestClient is the modern replacement for RestTemplate (deprecated in Spring 6+)
- Supports fluent API, blocking HTTP calls, and built-in timeout/error handling
- `@Bean` approach allows centralized configuration for Shelly bulb base URL, connect/read timeouts
- No additional HTTP client libraries needed (RestClient uses underlying HTTP client)

**Alternatives Considered**:
- WebClient (reactive): Rejected - adds complexity for a synchronous demo use case
- RestTemplate: Rejected - deprecated, explicitly forbidden by PRD
- Apache HttpClient directly: Rejected - RestClient provides Spring integration without extra dependencies

**Implementation Notes**:
```java
@Bean
public RestClient shellyRestClient(RestClient.Builder builder, ShellyConfig config) {
    return builder
        .baseUrl(config.getBaseUrl())
        .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
        .build();
}
```

**References**:
- [Spring RestClient docs](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html#rest-restclient)
- Shelly Duo RGBW API: `http://{ip}/light/0?red={r}&green={g}&blue={b}&white={w}&turn=on`

---

### 2. Color Thief Integration Best Practices

**Decision**: Load Color Thief 2.4.0 via CDN, use canvas-based sampling on video frame

**Rationale**:
- CDN delivery (jsDelivr/unpkg) avoids build tools, aligns with PRD's "no bundlers" constraint
- Color Thief expects `<img>` or canvas, so must capture video frame to canvas before extraction
- Extract on manual click or auto timer (not every frame) to avoid performance overhead
- Use `getColor()` for single dominant color (simpler than `getPalette()` for demo)

**Alternatives Considered**:
- npm + bundler: Rejected - PRD forbids build tools
- Every-frame extraction: Rejected - too CPU-intensive, unnecessary for 3-second auto intervals
- Custom color quantization: Rejected - Color Thief 2.4.0 sufficient, avoid "complex color science"

**Implementation Notes**:
```javascript
// color-detector.js
import ColorThief from 'https://cdn.jsdelivr.net/npm/colorthief@2.4.0/+esm';

export function extractDominantColor(videoElement) {
    const canvas = document.createElement('canvas');
    canvas.width = videoElement.videoWidth;
    canvas.height = videoElement.videoHeight;
    const ctx = canvas.getContext('2d');
    ctx.drawImage(videoElement, 0, 0);
    
    const colorThief = new ColorThief();
    const [r, g, b] = colorThief.getColor(canvas);
    return { r, g, b, w: 0 }; // w calculated separately or set to 0
}
```

**References**:
- [Color Thief GitHub](https://github.com/lokesh/color-thief)
- Canvas API: [MDN drawImage](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/drawImage)

---

### 3. Cross-Browser MediaStream Best Practices

**Decision**: Use `navigator.mediaDevices.getUserMedia()` with constraint fallbacks, handle permissions explicitly

**Rationale**:
- `getUserMedia` is the modern standard API (supported in Chrome/Firefox/Safari)
- Must handle `NotAllowedError` (permission denied) and `NotFoundError` (no camera) gracefully
- Use `enumerateDevices()` to populate camera dropdown after permission granted
- Test on Safari (stricter permissions) and Firefox (different error messages)

**Alternatives Considered**:
- Legacy `navigator.getUserMedia`: Rejected - deprecated, inconsistent browser support
- Assuming permissions granted: Rejected - PRD requires graceful permission denial handling
- WebRTC libraries: Rejected - overkill for simple camera access

**Implementation Notes**:
```javascript
// camera.js
export async function listCameras() {
    try {
        await navigator.mediaDevices.getUserMedia({ video: true });
        const devices = await navigator.mediaDevices.enumerateDevices();
        return devices.filter(d => d.kind === 'videoinput');
    } catch (err) {
        if (err.name === 'NotAllowedError') {
            throw new Error('Camera permission denied');
        }
        throw err;
    }
}
```

**References**:
- [MDN getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
- [Browser compatibility table](https://caniuse.com/stream)

---

### 4. Shelly Duo RGBW API Integration

**Decision**: Use HTTP GET requests to Shelly's `/light/0` endpoint with query params for RGBW values

**Rationale**:
- Shelly Duo Gen1/Gen2 use simple HTTP API (no authentication on local network per PRD)
- GET endpoint: `http://{bulb-ip}/light/0?red={0-255}&green={0-255}&blue={0-255}&white={0-255}&turn=on`
- Timeout: 5 seconds (aligns with auto mode 5s latency target)
- Error handling: log 4xx/5xx responses, surface message to frontend for retry banner

**Alternatives Considered**:
- POST requests: Rejected - Shelly API uses GET for state changes
- CoAP protocol: Rejected - requires additional libraries, HTTP sufficient
- Authentication: Rejected - PRD specifies local network trust, no auth

**Implementation Notes**:
```java
// ShellyBulbService.java
public ColorResponse sendColor(ColorRequest request) {
    try {
        String response = restClient.get()
            .uri(uriBuilder -> uriBuilder
                .path("/light/0")
                .queryParam("red", (int)(request.r() * 255))
                .queryParam("green", (int)(request.g() * 255))
                .queryParam("blue", (int)(request.b() * 255))
                .queryParam("white", (int)(request.w() * 255))
                .queryParam("turn", "on")
                .build())
            .retrieve()
            .body(String.class);
        return new ColorResponse(true, null, request);
    } catch (RestClientException e) {
        return new ColorResponse(false, e.getMessage(), null);
    }
}
```

**References**:
- [Shelly HTTP API docs](https://shelly-api-docs.shelly.cloud/gen1/#shelly-duo-rgbw-light-0)

---

### 5. CSS Grid/Flexbox Layout Patterns for Demo UI

**Decision**: CSS Grid for main layout (header, video, controls, status), Flexbox for button groups and inline elements

**Rationale**:
- Grid provides 2D layout control for main app sections (easy to adjust from back of room)
- Flexbox better for 1D control groups (camera dropdown, manual/auto toggle, error banner)
- Large touch targets (50px+ buttons) via `min-height` + padding
- High contrast colors for visibility: dark background, bright accent colors for buttons

**Alternatives Considered**:
- Flexbox-only: Rejected - harder to maintain consistent spacing for complex layouts
- CSS frameworks (Bootstrap, Tailwind): Rejected - PRD forbids frameworks
- Absolute positioning: Rejected - poor responsive behavior, harder to maintain

**Implementation Notes**:
```css
/* styles.css */
body {
    display: grid;
    grid-template-areas:
        "header header"
        "video controls"
        "status status";
    grid-template-columns: 2fr 1fr;
    gap: 1rem;
    padding: 1rem;
    background: #1a1a1a;
    color: #f0f0f0;
}

.controls {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

button {
    min-height: 50px;
    padding: 0.75rem 1.5rem;
    font-size: 1.2rem;
    cursor: pointer;
}
```

**References**:
- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Touch target sizes (WCAG)](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html) - informational only, no WCAG requirement per spec

---

### 6. Playwright Browser Testing Strategy

**Decision**: Three test suites (manual-send, auto-mode, error-handling) × three browsers (Chrome, Firefox, Safari)

**Rationale**:
- Playwright supports Chrome/Firefox/Safari (WebKit) out of box
- Test real browser behavior (camera permissions, video rendering, timer accuracy)
- Mock Shelly API responses with Playwright route interception
- Run locally pre-commit, verify 3-hour stability via long-running test

**Alternatives Considered**:
- Selenium: Rejected - Playwright has better async handling and browser protocol access
- Cypress: Rejected - weaker cross-browser support (Safari requires workarounds)
- Manual testing only: Rejected - PRD requires executable tests

**Implementation Notes**:
```javascript
// playwright/manual-send.spec.js
const { test, expect } = require('@playwright/test');

test.describe('Manual color send', () => {
    test.beforeEach(async ({ page, context }) => {
        await context.grantPermissions(['camera']);
        await page.goto('http://localhost:8080');
    });

    test('sends color to bulb within 2 seconds', async ({ page }) => {
        await page.route('**/api/color', route => {
            route.fulfill({ status: 200, body: JSON.stringify({ success: true }) });
        });
        
        const startTime = Date.now();
        await page.click('#manual-send-button');
        await expect(page.locator('#success-toast')).toBeVisible({ timeout: 2000 });
        const elapsed = Date.now() - startTime;
        expect(elapsed).toBeLessThan(2000);
    });
});
```

**References**:
- [Playwright Documentation](https://playwright.dev/)
- [Cross-browser testing guide](https://playwright.dev/docs/test-configuration#projects)

---

## Summary of Decisions

| Component | Technology Choice | Key Rationale |
|-----------|------------------|---------------|
| Backend HTTP Client | Spring RestClient | Modern, blocking, built-in Spring 6+ |
| Frontend Color Extraction | Color Thief 2.4.0 (CDN) | No build tools, canvas-based sampling |
| Camera Access | `getUserMedia` API | Standard, cross-browser, handles permissions |
| Bulb API Protocol | HTTP GET with query params | Shelly standard, no auth on local network |
| Frontend Layout | CSS Grid + Flexbox | 2D layout control, no frameworks |
| Browser Testing | Playwright | Real browsers, cross-browser, route mocking |

**All NEEDS CLARIFICATION items resolved.** Ready for Phase 1 design.

# Feature Specification: Vibecoding Demo: RGBW Control App

**Feature Branch**: `001-rgbw-control`  
**Created**: 2025-11-19  
**Status**: Draft  
**Input**: User description: "Implement the feature specification based on the updated constitution for the Vibecoding Demo: RGBW Control App, including stack, architecture, behaviour mapping, and implementation sequence."

## Clarifications

### Session 2025-11-19

- Q: Are the 'demo operator' and 'presenter' the same persona or different? → A: Same persona
- Q: What are the performance targets for color sends in auto mode? → A: 2 seconds max latency for manual sends, 5 seconds for auto
- Q: Should the bulb API calls include any authentication? → A: No authentication, trust local network
- Q: What rate limiting assumptions should be made for the Shelly bulb API? → A: No rate limiting
- Q: What accessibility standards should the UI meet? → A: None

## User Scenarios & Testing *(mandatory)*

Note: The demo operator and presenter are the same persona - a single individual handling both app setup and live narration during the 3-hour demo.

### User Story 1 - Manual bulb control with live preview (Priority: P1)

The demo operator launches the SPA, picks a camera, observes a live preview, and picks a dominant color that should immediately change the local Shelly Duo GU10 bulb so the audience sees the physical light responding to the feed.

**Why this priority**: Manual control is the headline behaviour that proves the webcam-to-bulb loop, so it must be stable before presenting auto behaviours.

**Independent Test**: Start the app, choose a camera, click the manual send button, and verify that the backend responds under 2 seconds while the frontend highlights the confirmation indicator.

**Acceptance Scenarios**:

1. **Given** the app is running, **When** the user hovers over a color swatch, **Then** the preview indicator updates and the manual send button becomes enabled.
2. **Given** the user sends a color, **When** the backend acknowledges the delivery, **Then** both the UI toast and the physical bulb reflect the new color across Chrome, Firefox, and Safari.

---

### User Story 2 - Auto mode streaming dominant colors every 3 seconds (Priority: P2)

The presenter switches to auto mode so the UI samples the video feed every three seconds, sends the measured color without manual input, and keeps the feedback widgets synchronized with each push.

**Why this priority**: Auto mode keeps the app engaged for the 3-hour demonstration while the operator narrates, so it must be reliable after manual control is working.

**Independent Test**: Toggle auto mode, wait for at least two cycles, and verify Playwright captures the repeated POST requests and that the UI highlights the auto pipeline status.

**Acceptance Scenarios**:

1. **Given** auto mode is active, **When** the timer triggers, **Then** the frontend issues a POST to `/api/color` every 3 ± 0.5 seconds and updates the “last auto send” timestamp.

---

### User Story 3 - Graceful offline/error handling (Priority: P3)

The demo keeps running even if the Shelly bulb is unreachable, the camera temporarily disconnects, or HTTP calls fail by surfacing clear banners and retry hooks without crashing the SPA.

**Why this priority**: Live demos often encounter networking glitches, so failures need to be visible and recoverable before adding more elaborate features.

**Independent Test**: Simulate RestClient failures or camera disconnects and verify the UI shows the error banner, offers retry controls, and the app stays responsive.

**Acceptance Scenarios**:

1. **Given** the Shelly call times out, **When** the backend passes the error message, **Then** the frontend displays a banner with the text and a retry button within the same request cycle.
2. **Given** the browser event indicates camera loss, **When** the user reopens the dropdown, **Then** the app allows re-selection without reloading the page.

---

### Edge Cases

- Denied camera permissions followed by re-granting them without restarting the demo.
- Auto timer halts when the video element is hidden or paused to prevent background retries.
- Error banners persist for a minimum of five seconds before auto-dismissing so the presenter can act.
- No rate limiting assumed for Shelly bulb API calls; auto mode sends every 3 seconds without throttling.

## Architecture & Behaviour Mapping

### Tech stack (per PRD)

- **Backend**: Java 25 + Spring Boot 3.5.6 + Maven 3.9+, single Spring Boot application with a REST controller that delivers the SPA and exposes `/api/color`. Requests to the Shelly Duo GU10 RGBW bulb must use Spring’s `RestClient` (no `RestTemplate`) and target the local IP provided at demo time.
- **Frontend**: Single-page HTML5 + ES2024 JavaScript modules, Color Thief 2.4.0 for dominant color extraction, and layout built with CSS Grid/Flexbox to stay visible from the back of a room.

### Backend components

- `VibeColorController`: exposes `GET /` to serve `index.html`, `POST /api/color` for manual sends, and `PUT /api/auto` for starting/stopping auto mode.
- `ShellyBulbService`: encapsulates `RestClient` configuration (base URL, timeouts) and translates `ColorRequest` records into Shelly REST calls, surfacing errors in a consistent DTO.
- `ColorRequest`/`ColorResponse` records: capture RGBW values, the detected palette, and success indicators without embedding view logic.
- `ShellyConfig`: simple configuration class (prefers `@ConfigurationProperties`) to keep bulb IP/port and retry limits centralized.

### Frontend components

- `index.html`: camera dropdown, `<video>` preview, dominant color swatch, manual send button, auto mode toggle, error banner, and timestamped status line.
- `app.js`: modular logic that wires the DOM (camera manager, color detector, bulb client) and exposes a `startAutoMode`/`stopAutoMode` API.
- `camera.js`/`color-detector.js`: handle MediaStream acquisition, Color Thief sampling, and cross-browser permission handling.
- `styles.css`: grid/flex layout with large (50px+) touch targets, high-contrast colors, and responsive fallback for Safari/Firefox.

### Behaviour mapping (backend ↔ frontend ↔ tests)

- **Camera preview**: Backend serves the static SPA; frontend wires `<video>` via `camera.js` and `ColorThief`. Tests: Playwright/browser tests verify preview appears in Chrome/Firefox/Safari; unit tests confirm `camera.js` exposes the expected API surface.
- **Manual send**: Frontend POSTs to `/api/color` with the swatch values; backend controller forwards the request to `ShellyBulbService`. Tests: Playwright simulates a button click and checks for confirmation UI (browser), while `@WebMvcTest`/unit tests verify the controller handles `ColorRequest` and returns success or error payloads (contract/unit).
- **Auto mode**: Frontend timer fires every 3 seconds, reuses the manual send pipeline, and updates an auto-status banner; backend reuses the same `/api/color` endpoint (no new API needed). Tests: Playwright asserts the repeated POST cadence on Chrome and Firefox; unit tests validate the timer logic and that repeated color pushes respect the 3 ± 0.5 second window.
- **Offline/error handling**: `ShellyBulbService` catches `RestClientException`, returns a structured error object, and logs the event; frontend displays a retry banner and preserves the last successful color. Tests: Playwright simulates 5xx responses or network failures and looks for the error banner (browser); unit tests mock `RestClient` failures to ensure the service surfaces a retry-friendly DTO.
- **Cross-browser support**: CSS + JS use standard DOM APIs (no frameworks) to ensure Chrome/Firefox/Safari compatibility. Tests: Playwright suites execute the same flows across the three browsers listed in the PRD (browser tests only).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Backend MUST expose `POST /api/color` that accepts a `ColorRequest` with RGBW floats, a source tag, and optional manual/auto flags, then sends a REST call to the configured Shelly Duo GU10 bulb using Spring's `RestClient`.
- **FR-002**: SPA MUST enumerate available cameras, show a live `<video>` preview, display the dominant color from Color Thief 2.4.0, and enable a large manual send button when a valid color is ready.
- **FR-003**: Auto mode toggle MUST start/stop a timer that samples the preview every 3 seconds, reuses the manual send pipeline, and updates the “last auto send” status line.
- **FR-004**: Backend and frontend MUST detect Shelly errors or camera interruptions, show a banner with clear error copy, and allow retries without reloading the demo page.
- **FR-005**: UI and backend MUST behave consistently across Chrome, Firefox, and Safari, using only HTML5/ES2024/CSS Grid/Flexbox and avoiding frameworks or build tools outside the PRD scope.
- **FR-006**: The implementation MUST explicitly omit the out-of-scope items listed in the PRD (no database, WebSockets, MQTT, Docker, frontend frameworks, build tools, complex color science, etc.).

### Out of scope (enforced per PRD)

- No databases, connection pools, or persistence layers beyond in-memory state.
- No WebSocket or MQTT protocols; communication happens strictly over simple REST calls and static file delivery.
- No Docker/containerization, no frontend frameworks (React/Angular/Vue), and no build tools such as Webpack/Vite/Sass.
- No advanced color science (HSL/HSV conversions, Kelvin calculations) beyond the Color Thief dominant color sample.

### Key Entities *(include if feature involves data)*

- **ColorRequest**: Record capturing `r/g/b/w` values, `source` (manual/auto), and `timestamp`, used by both controller and service.
- **ColorResponse**: Record describing success/failure, error message, and last successful palette sample, returned to the frontend.
- **CameraSelection**: Lightweight frontend DTO representing device ID, label, and permission status for each detected camera.

## Non-Functional Quality Attributes

### Performance

- Manual color sends: Backend acknowledgement and bulb color change within 2 seconds for 95% of attempts.
- Auto mode color sends: Backend acknowledgement and bulb color change within 5 seconds for 95% of attempts.

### Security & Privacy

- Bulb API calls: No authentication, trust local network.

### Compliance / Regulatory Constraints

- Accessibility standards: None required.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Manual color sends result in backend acknowledgement and bulb color change within 2 seconds for 95% of attempts across Chrome, Firefox, and Safari.
- **SC-002**: Auto mode POSTs fire every 3 ± 0.5 seconds for at least two consecutive cycles while the timer reports “last auto send” updates in the UI.
- **SC-003**: Playwright/browser tests detect error banners whenever the Shelly call fails, and the retry action resolves the issue without refreshing the page in 90% of simulated failure cases.
- **SC-004**: The SPA runs for the full 3-hour demo window without crashing or freezing on the supported browsers.

## Implementation Sequence (broad strokes)

1. **Bootstrap the Spring Boot + Maven backend**: create `pom.xml`, configure `application.properties` (bulb IP, timeout), wire `RestClient`, and add `VibeColorController`/`ShellyBulbService` stubs.
2. **Drive the manual send flow**: implement `ColorRequest/ColorResponse` records, connect the controller to the service, and translate service failures into consistent DTOs/logging.
3. **Build the SPA shell**: craft `index.html`, modular `app.js`/`camera.js`/`color-detector.js`, and `styles.css` per grid/flex guidance while wiring `Color Thief 2.4.0`.
4. **Hook manual + auto behaviours**: enable camera selection, manual send button, auto timer, error banner, and status line; ensure POST requests target `/api/color` and rehydrate the UI on success/failure.
5. **Add tests and validation**: write backend unit/contract tests for the controller/service, Playwright/browser tests covering manual send, auto mode, offline handling, and cross-browser permutations, then verify `mvn spring-boot:run` keeps the app running for the demo duration.

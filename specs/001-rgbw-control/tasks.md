# Tasks: Vibecoding Demo: RGBW Control App

**Input**: Design documents from `/specs/001-rgbw-control/`
**Prerequisites**: plan.md ✅, spec.md ✅, research.md ✅, data-model.md ✅, contracts/ ✅

**Tests**: Tests are NOT explicitly requested in the spec, but behavior validation is required. Implementation includes backend unit/contract tests (JUnit) and browser integration tests (Playwright) per spec requirements.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

Per plan.md: Web application with `backend/` structure at repository root.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create backend directory structure: `backend/src/main/java/com/vibecoding/rgbw/`, `backend/src/main/resources/`, `backend/src/test/java/`
- [ ] T002 Initialize Maven project with `pom.xml` at `backend/pom.xml` (Spring Boot 3.5.6, Java 25, dependencies per plan.md)
- [ ] T003 [P] Create `backend/src/main/resources/application.properties` with Shelly bulb config placeholders
- [ ] T004 [P] Create Spring Boot main application class in `backend/src/main/java/com/vibecoding/rgbw/RgbwApplication.java`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 Create `ColorRequest` record in `backend/src/main/java/com/vibecoding/rgbw/model/ColorRequest.java` with validation annotations
- [ ] T006 [P] Create `ColorResponse` record in `backend/src/main/java/com/vibecoding/rgbw/model/ColorResponse.java`
- [ ] T007 [P] Create `ShellyConfig` configuration class in `backend/src/main/java/com/vibecoding/rgbw/config/ShellyConfig.java` with `@ConfigurationProperties("shelly")`
- [ ] T008 Create `RestClient` bean configuration in `backend/src/main/java/com/vibecoding/rgbw/config/RestClientConfig.java` using `ShellyConfig`
- [ ] T009 Create base `ShellyBulbService` in `backend/src/main/java/com/vibecoding/rgbw/service/ShellyBulbService.java` with RestClient injected
- [ ] T010 Create base `VibeColorController` in `backend/src/main/java/com/vibecoding/rgbw/controller/VibeColorController.java` with `@RestController`
- [ ] T011 Create static resources directory structure: `backend/src/main/resources/static/`, `static/js/`, `static/css/`
- [ ] T012 [P] Create base `index.html` in `backend/src/main/resources/static/index.html` with HTML5 shell (no functionality yet)

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Manual bulb control with live preview (Priority: P1) 🎯 MVP

**Goal**: Demo operator can select camera, see live preview, extract dominant color, and manually send it to bulb with <2s response time

**Independent Test**: Start app, choose camera, click manual send button, verify backend responds <2s and bulb changes color

### Backend Implementation for User Story 1

- [ ] T013 [US1] Implement `ShellyBulbService.sendColor(ColorRequest)` method: convert normalized RGBW to 0-255, build GET request to Shelly `/light/0` endpoint, return `ColorResponse`
- [ ] T014 [US1] Add timeout handling in `ShellyBulbService`: catch `RestClientException`, log error, return `ColorResponse` with `success=false` and error message
- [ ] T015 [US1] Implement `VibeColorController.sendColor(@RequestBody ColorRequest)` endpoint: `POST /api/color`, validate request, call service, return response
- [ ] T016 [US1] Add request validation in `VibeColorController`: check RGBW range [0.0-1.0], validate `source` enum, return 400 for invalid payloads
- [ ] T017 [US1] Configure `GET /` endpoint in `VibeColorController` to serve `index.html` from static resources

### Frontend Implementation for User Story 1

- [ ] T018 [P] [US1] Create `camera.js` module in `backend/src/main/resources/static/js/camera.js`: export `listCameras()` and `startPreview(deviceId, videoElement)`
- [ ] T019 [P] [US1] Implement `getUserMedia` logic in `camera.js`: handle permissions (`NotAllowedError`), enumerate devices, attach stream to video element
- [ ] T020 [P] [US1] Create `color-detector.js` module in `backend/src/main/resources/static/js/color-detector.js`: export `extractDominantColor(videoElement)`
- [ ] T021 [P] [US1] Implement Color Thief integration in `color-detector.js`: draw video frame to canvas, call Color Thief, return `{r, g, b, w}` normalized to [0.0-1.0]
- [ ] T022 [US1] Create `app.js` main module in `backend/src/main/resources/static/js/app.js`: wire camera dropdown, video preview, color swatch, manual send button
- [ ] T023 [US1] Implement manual send logic in `app.js`: on button click, call `extractDominantColor()`, POST to `/api/color`, handle success/error, show toast notification
- [ ] T024 [US1] Update `index.html`: add camera dropdown, video element, color swatch display, manual send button, success toast placeholder, load Color Thief 2.4.0 CDN
- [ ] T025 [US1] Create `styles.css` in `backend/src/main/resources/static/css/styles.css`: CSS Grid layout for main sections, large touch targets (50px+ buttons), high contrast colors
- [ ] T026 [US1] Add responsive styling in `styles.css`: Flexbox for control groups, video preview sizing, color swatch display, button hover states

### Backend Tests for User Story 1

- [ ] T027 [P] [US1] Create `ShellyBulbServiceTest` in `backend/src/test/java/com/vibecoding/rgbw/service/ShellyBulbServiceTest.java`: unit test with mocked `RestClient`
- [ ] T028 [P] [US1] Test `ShellyBulbService.sendColor()` success case: verify correct URL, query params (red/green/blue/white 0-255), return `ColorResponse` with `success=true`
- [ ] T029 [P] [US1] Test `ShellyBulbService.sendColor()` error case: mock `RestClientException`, verify `ColorResponse` with `success=false` and error message
- [ ] T030 [P] [US1] Create `VibeColorControllerTest` in `backend/src/test/java/com/vibecoding/rgbw/controller/VibeColorControllerTest.java`: `@WebMvcTest` contract test
- [ ] T031 [P] [US1] Test `POST /api/color` success: mock service success, verify 200 response with correct `ColorResponse` JSON
- [ ] T032 [P] [US1] Test `POST /api/color` validation: send invalid RGBW values (out of range), verify 400 response

### Browser Integration Tests for User Story 1

- [ ] T033 [P] [US1] Setup Playwright in `backend/src/test/resources/playwright/`: initialize config for Chrome/Firefox/Safari
- [ ] T034 [P] [US1] Create `manual-send.spec.js` in `backend/src/test/resources/playwright/manual-send.spec.js`: test manual color send flow
- [ ] T035 [US1] Implement Playwright test: grant camera permissions, select camera, wait for video, click manual send, mock `/api/color` response, verify toast <2s
- [ ] T036 [US1] Add cross-browser matrix to Playwright test: run manual-send test on Chrome, Firefox, Safari (WebKit)

**Checkpoint**: At this point, User Story 1 should be fully functional - manual color send works with <2s latency, tests pass

---

## Phase 4: User Story 2 - Auto mode streaming dominant colors every 3 seconds (Priority: P2)

**Goal**: Presenter can toggle auto mode to automatically sample and send colors every 3 seconds without manual intervention

**Independent Test**: Toggle auto mode ON, wait for 2+ cycles, verify Playwright captures repeated POST requests at 3±0.5s intervals and UI updates timestamp

### Backend Implementation for User Story 2

- [ ] T037 [US2] No new backend changes needed - reuse existing `POST /api/color` endpoint from User Story 1 (auto mode uses same API)

### Frontend Implementation for User Story 2

- [ ] T038 [US2] Add auto mode toggle UI in `index.html`: checkbox/switch labeled "Auto Mode", "Last auto send" timestamp display
- [ ] T039 [US2] Implement auto mode timer in `app.js`: export `startAutoMode()` and `stopAutoMode()` functions
- [ ] T040 [US2] Implement `startAutoMode()` logic: `setInterval` every 3000ms, call `extractDominantColor()`, POST to `/api/color` with `source:"auto"`, update timestamp
- [ ] T041 [US2] Implement `stopAutoMode()` logic: `clearInterval`, disable timer, reset UI state
- [ ] T042 [US2] Add auto mode toggle handler in `app.js`: on checkbox change, call `startAutoMode()` or `stopAutoMode()`, disable manual send button when auto active
- [ ] T043 [US2] Add auto mode status styling in `styles.css`: highlight active auto mode, style timestamp display, visual feedback for auto sends

### Browser Integration Tests for User Story 2

- [ ] T044 [P] [US2] Create `auto-mode.spec.js` in `backend/src/test/resources/playwright/auto-mode.spec.js`: test auto mode timer and repeated sends
- [ ] T045 [US2] Implement Playwright test: enable auto mode, intercept `/api/color` requests, verify 2+ requests occur at 3±0.5s intervals, verify timestamp updates
- [ ] T046 [US2] Test auto mode stop: toggle auto OFF, wait 5 seconds, verify no additional requests sent after stop

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently - manual send still works, auto mode cycles every 3s

---

## Phase 5: User Story 3 - Graceful offline/error handling (Priority: P3)

**Goal**: Demo stays responsive when Shelly bulb is unreachable or camera disconnects, showing clear error messages and retry options

**Independent Test**: Simulate RestClient failures or camera disconnect, verify UI shows error banner with retry button and app stays responsive

### Backend Implementation for User Story 3

- [ ] T047 [US3] Enhance error logging in `ShellyBulbService`: add detailed error messages for timeout, connection refused, 4xx/5xx responses
- [ ] T048 [US3] Add structured error responses in `VibeColorController`: catch service exceptions, return consistent error JSON format per OpenAPI spec

### Frontend Implementation for User Story 3

- [ ] T049 [US3] Add error banner UI in `index.html`: banner element with error message text and retry button
- [ ] T050 [US3] Implement error display logic in `app.js`: on `/api/color` failure (success=false or network error), show banner with `errorMessage`, auto-dismiss after 5s
- [ ] T051 [US3] Implement retry logic in `app.js`: on retry button click, resend last `ColorRequest`, clear error banner on success
- [ ] T052 [US3] Add camera disconnect handling in `camera.js`: listen for `MediaStream` ended event, allow re-selection without page reload
- [ ] T053 [US3] Add error banner styling in `styles.css`: high visibility (red/yellow), clear typography, large retry button, 5s fade-out animation

### Browser Integration Tests for User Story 3

- [ ] T054 [P] [US3] Create `error-handling.spec.js` in `backend/src/test/resources/playwright/error-handling.spec.js`: test error scenarios
- [ ] T055 [US3] Implement Playwright test: mock `/api/color` 500 error, verify error banner appears with message within same request cycle
- [ ] T056 [US3] Test retry flow: trigger error, click retry button, mock success response, verify banner clears and success toast appears
- [ ] T057 [US3] Test camera disconnect: simulate camera loss event (if possible), verify camera dropdown re-enables without app crash

**Checkpoint**: All user stories should now be independently functional - manual send, auto mode, and error handling all work

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T058 [P] Add edge case handling in `app.js`: halt auto timer when video element hidden/paused, handle camera permission re-grant without restart
- [ ] T059 [P] Add browser console logging in frontend modules: camera selection, color extraction, API requests (for demo troubleshooting)
- [ ] T060 [P] Add backend request logging: log all `/api/color` requests with RGBW values, source, response status, duration
- [ ] T061 Verify cross-browser compatibility: test full flow (manual, auto, error) on Chrome, Firefox, Safari
- [ ] T062 [P] Add JavaDoc comments to backend classes: `ShellyBulbService`, `VibeColorController`, config classes
- [ ] T063 [P] Add JSDoc comments to frontend modules: `camera.js`, `color-detector.js`, `app.js` exported functions
- [ ] T064 Run `mvn clean package` and verify build succeeds with no warnings
- [ ] T065 Run `mvn test` and verify all JUnit tests pass (service unit tests, controller contract tests)
- [ ] T066 Run `npx playwright test` and verify all browser integration tests pass across Chrome/Firefox/Safari
- [ ] T067 Run 3-hour stability test: start app with auto mode, leave running, verify no crashes or memory leaks
- [ ] T068 Follow quickstart.md validation: verify all setup steps work, bulb responds, camera permissions work, demo checklist complete

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup (Phase 1) completion - BLOCKS all user stories
- **User Stories (Phase 3-5)**: All depend on Foundational (Phase 2) completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Phase 6)**: Depends on all user stories (Phase 3-5) being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - Reuses US1 backend API but independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - Enhances US1/US2 error handling but independently testable

### Within Each User Story

- Backend implementation before frontend (establishes API contract)
- Frontend modules before main app wiring
- Core functionality before tests (write test shells first to define expectations, but implementation creates working tests)
- Tests validate story completion before moving to next priority

### Parallel Opportunities

#### Setup Phase (Phase 1)
- T003 (application.properties) and T004 (RgbwApplication.java) can run in parallel after T001-T002

#### Foundational Phase (Phase 2)
- T006 (ColorResponse) and T007 (ShellyConfig) can run in parallel after T005
- T011 (static dirs) and T012 (index.html) can run in parallel after T010

#### User Story 1 - Backend
- All backend tests (T027-T032) can run in parallel after T015-T017 complete

#### User Story 1 - Frontend
- T018 (camera.js) and T020 (color-detector.js) can run in parallel after T017
- T033 (Playwright setup) and T034 (test file) can run in parallel after T026

#### User Story 2
- T044 (test file creation) can run in parallel with T038-T043 frontend work

#### User Story 3
- T054 (test file creation) can run in parallel with T047-T053 implementation

#### Polish Phase (Phase 6)
- T058, T059, T060, T062, T063 (documentation/logging) can all run in parallel

---

## Parallel Example: User Story 1 Backend Tests

```bash
# Launch all backend tests for User Story 1 together after implementation:
Task: "Create ShellyBulbServiceTest in backend/src/test/java/.../ShellyBulbServiceTest.java"
Task: "Test ShellyBulbService.sendColor() success case"
Task: "Test ShellyBulbService.sendColor() error case"
Task: "Create VibeColorControllerTest in backend/src/test/java/.../VibeColorControllerTest.java"
Task: "Test POST /api/color success"
Task: "Test POST /api/color validation"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001-T004)
2. Complete Phase 2: Foundational (T005-T012) - CRITICAL
3. Complete Phase 3: User Story 1 (T013-T036)
4. **STOP and VALIDATE**: Run tests, verify manual send <2s, test on Chrome/Firefox/Safari
5. Deploy/demo if ready - **this is the MVP!**

### Incremental Delivery

1. **Foundation** (Phase 1-2): Setup + Foundational → T001-T012 complete → Foundation ready ✅
2. **MVP** (Phase 3): Add User Story 1 → T013-T036 complete → Test independently → Deploy/Demo (Manual color send works!) ✅
3. **Auto Mode** (Phase 4): Add User Story 2 → T037-T046 complete → Test independently → Deploy/Demo (Auto mode works!) ✅
4. **Error Handling** (Phase 5): Add User Story 3 → T047-T057 complete → Test independently → Deploy/Demo (Resilient demo!) ✅
5. **Polish** (Phase 6): Cross-cutting improvements → T058-T068 complete → Production ready ✅

Each phase adds value without breaking previous functionality.

### Parallel Team Strategy

With multiple developers:

1. **Team completes Setup + Foundational together** (T001-T012)
2. **Once Foundational is done (T012 complete)**:
   - **Developer A**: User Story 1 (T013-T036) - Manual send
   - **Developer B**: User Story 2 (T037-T046) - Auto mode (can start immediately, reuses backend)
   - **Developer C**: User Story 3 (T047-T057) - Error handling (can start immediately, enhances existing)
3. **Sync for integration testing** after all stories complete
4. **Team completes Polish together** (T058-T068)

---

## Task Count Summary

- **Phase 1 (Setup)**: 4 tasks
- **Phase 2 (Foundational)**: 8 tasks (BLOCKING)
- **Phase 3 (User Story 1 - P1)**: 24 tasks (Backend: 5, Frontend: 9, Backend Tests: 6, Browser Tests: 4)
- **Phase 4 (User Story 2 - P2)**: 10 tasks (Backend: 1, Frontend: 6, Browser Tests: 3)
- **Phase 5 (User Story 3 - P3)**: 11 tasks (Backend: 2, Frontend: 5, Browser Tests: 4)
- **Phase 6 (Polish)**: 11 tasks
- **Total**: 68 tasks

### Parallel Opportunities Identified

- **Setup phase**: 2 tasks can run in parallel
- **Foundational phase**: 3 tasks can run in parallel
- **User Story 1**: 10+ tasks can run in parallel (frontend modules, backend tests)
- **User Story 2**: 2+ tasks can run in parallel
- **User Story 3**: 2+ tasks can run in parallel
- **Polish phase**: 5+ tasks can run in parallel

### MVP Scope (Recommended)

**Just User Story 1 (Phase 1-3)**: 36 tasks total
- Delivers core demo capability: camera → color detection → manual bulb control
- Proves technical feasibility
- Ready for initial demo/feedback
- Estimated: 2-3 days for single developer, 1-2 days for team

---

## Notes

- **[P] marker**: Tasks with this marker can run in parallel (different files, no blocking dependencies)
- **[Story] label**: Maps task to specific user story for traceability (US1, US2, US3)
- **Test strategy**: Backend tests validate API contract/unit logic; Playwright tests validate full browser behavior
- **Commit strategy**: Commit after each task or logical group (e.g., all T027-T032 backend tests together)
- **Validation checkpoints**: Stop at each phase checkpoint to validate story works independently before proceeding
- **3-hour demo target**: T067 validates the critical "runs for 3 hours without crashing" requirement from spec
- **Cross-browser requirement**: All browser tests (T035, T036, T045, T046, T055-T057) run on Chrome/Firefox/Safari per spec
- **No build tools**: Frontend uses vanilla JS modules, Color Thief via CDN - aligns with PRD constraints

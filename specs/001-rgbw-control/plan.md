# Implementation Plan: Vibecoding Demo: RGBW Control App

**Branch**: `001-rgbw-control` | **Date**: 2025-11-19 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-rgbw-control/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Build a single-page web application that captures webcam video, extracts dominant colors using Color Thief, and sends color commands to a local Shelly Duo GU10 RGBW bulb. The app supports both manual color selection and auto mode (3-second intervals) with graceful error handling. Backend uses Java 25 + Spring Boot 3.5.6 + Maven, frontend uses vanilla HTML5/ES2024/CSS Grid. Target: stable 3-hour conference demo with cross-browser support (Chrome/Firefox/Safari) and no external dependencies (no DB, WebSockets, Docker, or build tools).

## Technical Context

**Language/Version**: Java 25 (backend), ES2024 JavaScript (frontend)  
**Primary Dependencies**: Spring Boot 3.5.6, Spring RestClient, Color Thief 2.4.0  
**Storage**: N/A (in-memory state only, no persistence)  
**Testing**: JUnit 5 + Spring @WebMvcTest (backend unit/contract), Playwright (browser integration)  
**Target Platform**: Local network, Chrome/Firefox/Safari browsers  
**Project Type**: Web application (single Spring Boot backend + vanilla SPA frontend)  
**Performance Goals**: Manual sends <2s (95%), auto sends <5s (95%)  
**Constraints**: 3-hour demo stability, no cloud/DB/WebSockets/Docker, no frontend frameworks/build tools  
**Scale/Scope**: Single-user demo, ~5 core screens/states, minimal API surface (2-3 endpoints)

## Constitution Check (Phase 1 Re-evaluation)

*Re-checked after Phase 1 design completion.*

| Principle | Check | Status |
|-----------|-------|--------|
| **Simplicity first** | No cloud services, databases, Docker, WebSockets, or frontend frameworks per PRD | ✅ PASS |
| **Small, reversible changes** | Incremental implementation sequence defined in spec, linear commits planned | ✅ PASS |
| **Behavior-first** | User stories map to observable outcomes (manual send, auto mode, error handling) | ✅ PASS |
| **Clear naming** | Components named by function: `VibeColorController`, `ShellyBulbService`, `camera.js` | ✅ PASS |
| **Testing & quality** | Playwright + JUnit tests tied to acceptance scenarios, behavior-driven | ✅ PASS |

**Additional Phase 1 Validation**:
- ✅ **Data model**: All entities documented with validation rules, no persistence layer introduced
- ✅ **API contracts**: OpenAPI spec defines clear request/response schemas, error handling
- ✅ **Quickstart**: Minimal setup steps documented, troubleshooting included
- ✅ **Agent context**: Updated with Java 25, Spring Boot 3.5.6, Color Thief 2.4.0

**Result**: All constitution principles remain satisfied after Phase 1 design. No complexity violations introduced. Ready for Phase 2 (task generation via `/speckit.tasks`).

## Project Structure

### Documentation (this feature)

```text
specs/001-rgbw-control/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
│   └── color-api.yaml  # OpenAPI spec for /api/color endpoint
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
# Web application (backend + frontend SPA)
backend/
├── src/main/
│   ├── java/com/vibecoding/rgbw/
│   │   ├── RgbwApplication.java           # Spring Boot main
│   │   ├── controller/
│   │   │   └── VibeColorController.java   # REST controller + static file serving
│   │   ├── service/
│   │   │   └── ShellyBulbService.java     # RestClient wrapper for Shelly API
│   │   ├── model/
│   │   │   ├── ColorRequest.java          # RGBW + source + timestamp
│   │   │   └── ColorResponse.java         # Success/error + last palette
│   │   └── config/
│   │       └── ShellyConfig.java          # @ConfigurationProperties for bulb IP/port
│   └── resources/
│       ├── application.properties         # Bulb config, timeouts
│       └── static/                        # SPA assets served by Spring Boot
│           ├── index.html
│           ├── js/
│           │   ├── app.js                 # Main wiring + auto mode logic
│           │   ├── camera.js              # MediaStream + permission handling
│           │   └── color-detector.js      # Color Thief integration
│           └── css/
│               └── styles.css             # Grid/Flexbox layout
└── src/test/
    ├── java/com/vibecoding/rgbw/
    │   ├── controller/
    │   │   └── VibeColorControllerTest.java  # @WebMvcTest contract tests
    │   └── service/
    │       └── ShellyBulbServiceTest.java    # Unit tests with mocked RestClient
    └── resources/
        └── playwright/                      # Browser integration tests
            ├── manual-send.spec.js
            ├── auto-mode.spec.js
            └── error-handling.spec.js

pom.xml                                      # Maven dependencies: Spring Boot, RestClient
```

**Structure Decision**: Web application pattern selected because spec defines backend API + frontend SPA. Backend serves static assets and REST endpoints from a single Spring Boot application (no separate web server). Frontend uses vanilla JS modules (no build step) loaded directly by browsers. Tests colocated: backend unit/contract in `src/test/java`, Playwright specs in `src/test/resources/playwright`.

## Complexity Tracking

**No violations detected.** The design adheres to all constitution principles without requiring justification for additional complexity.

---

## Phase Summary

### Phase 0: Research ✅ COMPLETE

**Artifact**: [research.md](./research.md)

**Key Decisions**:
- Spring Boot RestClient for Shelly API calls (blocking HTTP, built-in timeouts)
- Color Thief 2.4.0 via CDN (no build tools, canvas-based sampling)
- `getUserMedia` API for camera access (standard, cross-browser, permission handling)
- HTTP GET to Shelly `/light/0` endpoint (no auth, local network trust)
- CSS Grid + Flexbox for layout (2D + 1D control, no frameworks)
- Playwright for browser testing (Chrome/Firefox/Safari, route mocking)

### Phase 1: Design & Contracts ✅ COMPLETE

**Artifacts**:
- [data-model.md](./data-model.md): Entities (ColorRequest, ColorResponse, CameraSelection, ShellyConfig)
- [contracts/color-api.yaml](./contracts/color-api.yaml): OpenAPI spec for `/api/color`
- [quickstart.md](./quickstart.md): Build, run, test instructions

**Key Deliverables**:
- Data model with validation rules (all entities request/config scoped, no persistence)
- REST API contract (POST `/api/color`, error handling, examples)
- Minimal setup guide (10-minute setup, 3-hour demo checklist)
- Agent context updated (Java 25, Spring Boot 3.5.6, Color Thief)

### Phase 2: Task Generation ⏳ PENDING

**Next Command**: `/speckit.tasks`

**Expected Output**: `tasks.md` with:
- Granular implementation steps for backend (controller, service, config, records)
- Granular implementation steps for frontend (HTML, JS modules, CSS)
- Test task breakdown (JUnit contract/unit tests, Playwright browser tests)
- Dependency setup (pom.xml, Color Thief CDN, Playwright install)
- Validation checkpoints (build success, test pass, 3-hour stability)

**Stop Here**: Per mode instructions, `/speckit.plan` ends after Phase 1. Run `/speckit.tasks` to proceed with implementation planning.

---

## Generated Artifacts Summary

| Artifact | Path | Purpose |
|----------|------|---------|
| Implementation Plan | `specs/001-rgbw-control/plan.md` | This file - technical context, structure, phases |
| Research | `specs/001-rgbw-control/research.md` | Technology choices, best practices, alternatives |
| Data Model | `specs/001-rgbw-control/data-model.md` | Entities, validation, relationships |
| API Contract | `specs/001-rgbw-control/contracts/color-api.yaml` | OpenAPI spec for REST endpoints |
| Quickstart | `specs/001-rgbw-control/quickstart.md` | Build, run, test instructions |

**Branch**: `001-rgbw-control`  
**Next Step**: Run `/speckit.tasks` to generate implementation task breakdown


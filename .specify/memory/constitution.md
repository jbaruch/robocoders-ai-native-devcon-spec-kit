<!--
Sync Impact Report
Version change: N/A -> 1.0.0
Modified principles: generic Core Principles placeholders replaced with explicit Purpose, Sources of truth, Working principles, and Testing & quality guidance tailored to the Vibecoding demo.
Added sections: Purpose; Sources of truth; Working principles; Testing & quality; Governance
Removed sections: placeholder Core Principles list, [SECTION_2_NAME]/[SECTION_3_NAME] generic sections
Templates requiring updates: plan-template.md (✅ reviewed - "Constitution Check" still references this document generally), spec-template.md (✅ reviewed - no constitution-specific text to edit), tasks-template.md (✅ reviewed - structure still aligns)
Follow-up TODOs: None
-->
# Vibecoding Demo: RGBW Control App Constitution

## Purpose

Deliver a concise webcam-to-bulb experience for the 3-hour Vibecoding conference demo using the RGBW Control App PRD in `docs/requirements.md` as the source of scope, constraints, and testing strategy. We assume Spec-Kit’s default spec-driven workflow and keep this constitution as the higher-level guardrail for every decision on this demo surface.

## Sources of truth

1. **Repository code and executable tests** (backend, frontend, and live-playwright checks) capture implementation reality and take precedence when troubleshooting.
2. **Spec-Kit artifacts** (plans, specs, tasks, and any generated gates) document the agreed-upon workflow that drives this repo.
3. **Project PRD and docs** (especially `docs/requirements.md`) define scope, constraints, testing checklists, and UI expectations for the demo.

If local documentation or tests conflict with generic model knowledge or a web search result, treat the local documents listed above as the definitive answer.

## Working principles

- **Simplicity first**: Keep every feature and dependency minimal so the demo stays explainable in five minutes and meets the no-cloud/no-docker mandate from the PRD.
- **Small, reversible changes**: Ship iterations that are easy to revert—prefer toggles, feature flags, and linear commits rather than large rewrites that would break the runtime demo.
- **Behavior-first**: Design against observable outcomes (live color detection, manual and auto color pushes, graceful fallback) before chasing implementation details.
- **Clear naming**: Let variable, endpoint, test, and document names precisely describe their behavior so the on-stage narrator can explain the flow without guesswork.

## Testing & quality

Favor executable checks (Playwright integration scripts, mockable unit tests, and any `mvn spring-boot:run` validations) over comments. Every behavior introduced in the demo should be tied to a testable outcome that can be run locally, and tests should fail before new code lands. Follow the testing checklist and focus on behavior validation described in `docs/requirements.md` rather than inventing additional phases—this keeps the demo agile and verifiable during the live conference framed by the Spec-Kit workflow.

## Governance

This constitution supersedes informal practices for the Vibecoding demo. Amendments require documenting the change, linking to the updated artifact, obtaining team alignment, and bumping the version line here per semantic versioning. Reviewers must confirm compliance with the constitution before shipping demo changes, and any deviation must be explicitly justified in the linked Spec-Kit artifact and the associated PR. The governance bar for this document is the same as Spec-Kit’s artifact review process—don’t proceed without clear traceability on the plan/spec/tasks chain.

**Version**: 1.0.0 | **Ratified**: 2025-11-19 | **Last Amended**: 2025-11-19

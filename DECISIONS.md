# Technical Decisions

## 2026-12-17 — Approved Technology Stack

- Decision: Use the technology stack in the master project prompt.
- Reason: The stack is explicitly approved for the final-year project and aligns with the required frontend, backend, ML, RAG, database, voice, and deployment features.
- Alternatives considered: No alternatives are approved at this stage.
- Status: Approved.

## 2026-12-17 — Controlled Ten-Milestone Delivery

- Decision: Implement the project in ten weighted milestones, one current milestone at a time.
- Reason: This keeps scope controlled, preserves progress, and prevents unverified future work from being counted as complete.
- Alternatives considered: Completing the entire application in one session was rejected because it conflicts with the approved incremental workflow.
- Status: Approved.

## 2026-12-17 — Persistent Progress Documentation

- Decision: Maintain `PROJECT_PROGRESS.md`, `DAILY_PROGRESS_LOG.md`, `TASK_TRACKER.md`, `ARCHITECTURE.md`, `DECISIONS.md`, and `SESSION_HANDOFF.md` in the project root.
- Reason: These files provide resumable, auditable project state and prevent progress from being lost between sessions.
- Alternatives considered: Reliance on chat history alone was rejected.
- Status: Approved.

## 2026-12-17 — First Session Scope

- Decision: Create the project structure and baseline documentation before dependency scaffolding.
- Reason: The repository was empty, and the current environment did not provide Node.js/npm. This establishes a verified baseline without inventing application code.
- Alternatives considered: Installing Node.js or scaffolding the frontend without verifying the environment was rejected for this session.
- Status: Approved.


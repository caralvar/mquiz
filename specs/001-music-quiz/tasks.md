# Tasks: Music Listening Quiz

**Input**: `spec.md` and `plan.md`

**Prerequisites**: plan.md and spec.md

## Phase 1: Setup

- [ ] T001 Create the source and test directory structure
- [ ] T002 [P] Initialize the Python project and add FastAPI, Jinja, SQLAlchemy, SQLite, and pytest dependencies
- [ ] T003 [P] Add pytest configuration and formatting/linting settings
- [ ] T004 Create the FastAPI application and `/health` route
- [ ] T005 Add a test for `/health`

**Checkpoint**: The application starts and passes its first route test.

## Phase 2: Foundational Quiz Infrastructure

- [ ] T006 Create provider-neutral `Track` and `Round` models in `src/models/quiz.py`
- [ ] T007 Implement reveal-tier progression in `src/services/quiz_service.py`
- [ ] T008 Implement server-side score calculation
- [ ] T009 Implement distractor selection with uniqueness and history constraints
- [ ] T010 [P] Add unit tests for reveal tiers and scoring boundaries
- [ ] T011 [P] Add unit tests for distractor uniqueness and duplicates
- [ ] T012 Add provider protocol definitions in `src/providers/base.py`

**Checkpoint**: Quiz rules pass unit tests independently of FastAPI and Spotify.

## Phase 3: User Story 1 - Complete a Demo Quiz (Priority: P1)

- [ ] T013 [P] [US1] Create a licensed or locally owned demo track catalog
- [ ] T014 [P] [US1] Implement `DemoProvider`
- [ ] T015 [US1] Add quiz-session start and round-generation routes
- [ ] T016 [US1] Add server-owned reveal and answer endpoints
- [ ] T017 [US1] Create the four-choice Jinja quiz template
- [ ] T018 [US1] Add browser audio controls and reveal-tier behavior
- [ ] T019 [US1] Add round-summary and restart behavior
- [ ] T020 [US1] Add integration tests for the demo quiz flow

**Checkpoint**: The P1 demo MVP is complete and independently playable.

## Phase 4: User Story 2 - History-Based Choices (Priority: P2)

- [ ] T021 [P] [US2] Create Spotify track fixture files under `tests/fixtures/`
- [ ] T022 [US2] Implement normalized track mapping in `src/providers/spotify.py`
- [ ] T023 [US2] Cache listening snapshots in the SQLite repository
- [ ] T024 [US2] Integrate normalized snapshots with distractor selection
- [ ] T025 [US2] Add mapping and insufficient-history contract tests

**Checkpoint**: User Story 2 works with fixtures without live Spotify authorization.

## Phase 5: User Story 3 - Connect Spotify (Priority: P3)

- [ ] T026 [P] [US3] Add provider connection models and secure server-side storage
- [ ] T027 [US3] Implement Spotify authorization URL and callback routes
- [ ] T028 [US3] Validate OAuth state and callback errors
- [ ] T029 [US3] Implement token refresh and expiry handling
- [ ] T030 [US3] Implement provider disconnection and data deletion
- [ ] T031 [US3] Add authorization success, denial, expiry, and disconnect tests

**Checkpoint**: Spotify authorization and disconnection are complete.

## Phase 6: Playback, Accessibility, and Polish

- [ ] T032 Define and test the audio-source adapter boundary
- [ ] T033 Handle missing previews and provider-unavailable states
- [ ] T034 Add keyboard navigation and visible focus styles
- [ ] T035 Add narrow-screen layout tests
- [ ] T036 Add provider setup and local development documentation
- [ ] T037 Add privacy and disconnect UI copy
- [ ] T038 Run focused tests and the full test suite

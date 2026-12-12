# Feature Specification: Music Listening Quiz

**Feature Branch**: `001-music-quiz`

**Created**: 2026-12-11

**Status**: Draft

**Input**: Create a web quiz that plays a song excerpt and asks the user to identify the song or artist from four options drawn from their listening history. Longer listening reveals earn fewer points.

## User Scenarios & Testing

### User Story 1 - Complete a Demo Quiz (Priority: P1)

As a listener, I want to complete a four-choice round using licensed demo audio so that I can learn the game without configuring Spotify.

**Why this priority**: It establishes the complete core loop and is the safest independent MVP slice.

**Independent Test**: Start a demo quiz, play a 2-second clip, submit a wrong answer, reveal 5 seconds, submit the correct answer, and view the round summary.

**Acceptance Scenarios**:

1. **Given** a demo catalog, **When** I start a quiz, **Then** I receive one correct track and three distinct distractors.
2. **Given** an unanswered round, **When** I submit a wrong answer, **Then** the next reveal tier becomes available.
3. **Given** a round at 5 seconds, **When** I submit the correct answer, **Then** the server awards 70 points.
4. **Given** a completed round, **When** I open the summary, **Then** I see the correct artist and track title.

### User Story 2 - Receive History-Based Choices (Priority: P2)

As a Spotify user, I want quiz choices selected from music I usually listen to so that every question is relevant to me.

**Why this priority**: Listening-history personalization is the defining product feature.

**Independent Test**: Supply fixture listening-history tracks and verify that one correct answer plus three unique history tracks are selected.

**Acceptance Scenarios**:

1. **Given** a valid listening-history snapshot, **When** the provider creates a round, **Then** every distractor is in the user's history.
2. **Given** a track selected as correct, **When** choices are generated, **Then** that track is not duplicated as a distractor.

### User Story 3 - Connect Spotify (Priority: P3)

As a Spotify user, I want to authorize and disconnect provider access so that I control the listening data used by the quiz.

**Why this priority**: It adds provider integration after the independent demo and quiz engine work.

**Independent Test**: Complete a callback fixture, show the connected state, and disconnect while proving tokens are not exposed in browser responses.

**Acceptance Scenarios**:

1. **Given** an unauthenticated provider session, **When** I start Spotify authorization, **Then** the provider returns an authorization URL.
2. **Given** an authorization callback, **When** provider state is valid, **Then** the server creates a provider connection.
3. **Given** a provider connection, **When** I disconnect, **Then** server-side provider access is removed.

### Edge Cases

- Fewer than four usable tracks: show a clear insufficient-history state.
- Provider unavailable or expired: do not start an invalid round.
- Duplicate track names or artists: use provider-neutral track IDs for identity.
- Missing artwork or audio: render usable text and provider-appropriate fallback behavior.
- Direct answer or score API calls: server recomputes and validates all results.
- Page refresh: preserve or safely resume server-owned quiz state.

## Requirements

### Functional Requirements

- **FR-001**: System MUST present one correct track and three distinct incorrect choices.
- **FR-002**: System MUST support reveal tiers of 2, 5, 10, and 20 seconds.
- **FR-003**: Correct answers at 2, 5, 10, and 20 seconds MUST award 100, 70, 60, and 40 points respectively.
- **FR-004**: Wrong answers MUST unlock the next reveal tier rather than end the round.
- **FR-005**: The server MUST validate answer correctness and recalculate score.
- **FR-006**: System MUST provide a demo provider requiring no Spotify configuration.
- **FR-007**: The Spotify provider MUST map external track data to provider-neutral track models.
- **FR-008**: OAuth credentials and provider tokens MUST remain server-side.
- **FR-009**: A disconnected user MUST be unable to generate Spotify-based rounds.
- **FR-010**: The UI MUST support keyboard navigation and narrow-screen layouts.

### Key Entities

- **Track**: provider-neutral identity, title, artist, artwork, audio source, and duration.
- **QuizSession**: player, aggregate score, rounds, and state.
- **Round**: correct track, distractors, reveal tier, submitted answer, and result.
- **ProviderConnection**: provider identity and protected server-side authorization metadata.
- **ListeningSnapshot**: cached provider-neutral tracks associated with a user.

## Success Criteria

### Measurable Outcomes

- **SC-001**: A user can complete one demo round within 2 minutes.
- **SC-002**: 100% of generated rounds contain exactly one correct answer and three distinct incorrect choices.
- **SC-003**: Browser-only requests cannot alter a server-owned score.
- **SC-004**: Provider mapping tests pass for title, artist, track identity, artwork, and missing preview values.
- **SC-005**: Keyboard users can start, reveal, and answer a round without pointer input.

## Assumptions

- Python 3.13 is the initial development runtime.
- FastAPI, Jinja, HTMX, SQLAlchemy, SQLite, and pytest are the initial learning-oriented stack.
- The provider integration is Spotify first; YouTube Music is added through the same interface later.
- Spotify authorization availability and playback rights require separate runtime verification.
- Initial demo audio is licensed or locally owned and is not presented as Spotify catalog playback.

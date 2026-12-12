# Spotify Quiz Constitution

## Core Principles

### I. Provider-Neutral Quiz Domain

The quiz engine MUST use provider-neutral track and round models. Spotify, YouTube Music, and demo providers MUST implement adapters that translate external data into those models.

### II. Server-Owned Game Rules

Answer correctness, reveal state, and score calculation MUST be validated by the server. Browser state MUST NOT be trusted as the score source.

### III. Test-First Delivery

New quiz behavior SHOULD be specified by focused tests before implementation. Provider integrations SHOULD use recorded fixtures or mocks rather than live services in unit tests.

### IV. Licensed and Permitted Playback

The application MUST use licensed, explicitly permitted, or locally owned demo audio. It MUST NOT assume Spotify metadata grants browser playback or bypass provider playback rules.

### V. Simplicity and Learning Progression

Start with a FastAPI demo vertical slice using SQLite. Add provider integrations, caching, and authentication only after the local quiz loop is complete and tested.

### VI. Security and Privacy

OAuth secrets, access tokens, and refresh tokens MUST remain server-side. Session cookies MUST be signed and configured with appropriate Secure, HttpOnly, and SameSite settings.

### VII. Accessibility

The player MUST support keyboard operation, visible focus, semantic controls, loading states, and narrow-screen layouts.

## Additional Constraints

- MVP storage MUST use SQLite through SQLAlchemy.
- The MVP UI SHOULD use Jinja templates and HTMX before adding a separate frontend framework.
- Provider API failures MUST produce usable errors or fallback states.
- Listening data SHOULD be cached only when needed and deleted by the user's disconnect action.

## Development Workflow

- Work in independently testable vertical slices.
- Keep provider adapters, persistence, quiz rules, playback, and HTTP routing in separate modules.
- Run focused tests before broader validation.
- Record significant technology and provider decisions in the implementation plan.

## Governance

This constitution supersedes other implementation preferences in this repository. Amendments require an updated rationale, affected-plan review, and migration steps where needed.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11

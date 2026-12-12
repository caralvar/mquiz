# Implementation Plan: Music Listening Quiz

**Branch**: `001-music-quiz`

**Date**: 2026-12-11

**Spec**: [spec.md](./spec.md)

## Summary

Build a provider-independent quiz engine first, expose it through FastAPI, and add a licensed demo catalog. Add Spotify as an adapter and OAuth integration after the demo loop is complete. Keep correctness and score calculation server-side.

## Technical Context

**Language/Version**: Python 3.13

**Primary Dependencies**: FastAPI, Jinja, HTMX, SQLAlchemy, SQLite, pytest

**Storage**: SQLite for local MVP

**Testing**: pytest and FastAPI TestClient

**Target Platform**: Desktop and mobile web

**Project Type**: Server-rendered web application

**Performance Goals**: One quiz round starts within 1 second locally; provider cache requests avoid repeated history calls

**Constraints**: OAuth secrets and provider tokens remain server-side; audio use must be licensed or permitted

## Constitution Check

- Provider-neutral domain: PASS
- Server-owned scoring: PASS
- Test-first workflow: PASS
- Licensed playback: PASS
- Simplicity: PASS
- Security and privacy: PASS
- Accessibility: PASS

## System Design

```text
Browser
  -> FastAPI routes
     -> Quiz service
        -> Track repository
        -> Music provider interface
        -> Audio source adapter
  -> SQLite
```

### Provider Interface

```python
class MusicProvider(Protocol):
    def get_track(self, track_id: str) -> Track:
        ...

    def get_listening_tracks(self, user_id: str, limit: int) -> list[Track]:
        ...
```

Demo and Spotify implementations translate external tracks into provider-neutral `Track` objects.

### Scoring Transition

```text
2 seconds -> 100 points
5 seconds -> 70 points
10 seconds -> 60 points
20 seconds -> 40 points
wrong answer -> advance one tier
correct answer -> complete round
```

## Project Structure

```text
src/
├── app.py
├── models/
│   └── quiz.py
├── providers/
│   ├── base.py
│   └── demo.py
├── services/
│   └── quiz_service.py
└── templates/
    └── quiz.html

tests/
├── unit/
├── integration/
└── contract/

specs/001-music-quiz/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
└── tasks.md
```

**Structure Decision**: Use one deployable FastAPI application. Provider, persistence, quiz-domain, and presentation concerns remain separately testable.

## Complexity Tracking

No constitution exception is required for the MVP.

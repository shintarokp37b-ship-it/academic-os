# Academic OS

Public overview of a personal "academic operating system": an AI agent that turns a university LMS into a study system. The codebase is currently **private** because real personal university data is baked into its fixtures and tests — this repository is the staging ground for a sanitized open-source release.

## What it is

A solo-built personal agent (Python backend + Flutter app) that:

- syncs with the university LMS (manaba): assignments, quiz deadlines, course materials, announcements and grades
- turns lecture recordings into grounded notes (speech recognition plus board-image reading)
- generates self-test question decks from lecture materials — each card hides its hint behind a tap so you have to try recalling first, and answer-checking jumps to the exact passage in the original material
- mixes new questions with wrong-answer review synced from graded quizzes and spaced-repetition term review
- runs gamified study sessions, daily vocabulary cards and grade tracking
- drafts assignment answers grounded in lecture slides with verbatim citation checks — a human makes every actual submission

## Safety engineering

The part I care most about. The agent prepares; it never submits.

- Submissions are physically blocked by a browser-layer send-guard
- Provenance-first: every generated claim links back to a stored evidence row, and study questions carry a machine-checked flag if they merely transcribe the source instead of testing recall
- A drafted answer reaches the pre-fill stage only after passing a verbatim grounding check against the authoritative source; anything uncertain is demoted to needs-review
- The 24/7 cloud loop holds a fencing lease with a monotonic token; its abort signal derives from `BaseException` so cost-cap failures cannot be swallowed by fail-soft handlers, and LLM spend goes through a run-scoped ledger that fails closed when missing

## Status

- Private codebase: Python (4,300+ passing tests) plus a Flutter app; cloud residency on Fly.io in progress
- This repository: overview and roadmap only, no code yet

## Roadmap to open source

1. Extract core modules free of personal data (fixtures and tests currently contain real university data)
2. Fresh history, full-history secret scan, neutral fixtures
3. Publish here under MIT, piece by piece

Built almost entirely with Claude Code, with a second engine used for independent code review.

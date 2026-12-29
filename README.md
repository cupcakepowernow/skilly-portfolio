# Skilly

**Accessible workforce learning, with coaching built around the person.**

Skilly is a full-stack learning and coaching pilot designed to support people with intellectual and developmental disabilities (IDD) as they develop workplace routines and confidence. Its first use case focuses on training restaurant bussers with approachable learning activities, visual prompts, and structured support before and during shifts.

## The problem

Workplace training often assumes that learners can absorb long verbal instructions, remember multi-step routines, and independently translate practice into real-world performance. Skilly explores a more accessible approach: breaking skills into manageable steps and enabling job coaches to provide consistent, individualized support.

## What the pilot supports

- Visual, step-by-step skill learning and focused pre-shift preparation.
- A learner-facing experience with clear language and optional in-shift prompts.
- A help request pathway for learners who need additional support.
- Coach workflows for documenting direct observations, progress, and next steps.
- Reviewed reports that distinguish learning activity from performance observed at work.

## Technical stack

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Application API | Node.js, Express |
| Data storage | SQLite |
| Automated testing | Vitest, Playwright, axe accessibility checks |
| Development workflow | Git, GitHub Actions |

## Engineering highlights

- Developed learner and coach experiences around distinct user needs.
- Structured learning progress separately from verified workplace performance.
- Designed accessible interfaces using clear language, visual cues, and predictable interactions.
- Built review-oriented reporting workflows with audience-appropriate information.
- Incorporated automated functional and accessibility checks into the development workflow.

## Technical documentation

| Document | Focus |
| --- | --- |
| [Architecture](docs/architecture.md) | Application layers, interaction flows, and data boundaries |
| [Technical decisions](docs/technical-decisions.md) | Accessibility, progress modeling, and pilot scope |
| [Security & privacy](docs/security-and-privacy.md) | Role boundaries, reviewed sharing, and production considerations |

## Project status

Skilly is a pilot application, not a publicly deployed production service. This repository is a **public technical case study**; application source code and private pilot information are intentionally excluded. Screenshots will be added only from a verified demo using fictional learner data.

Built by [Audrey Kirwin](https://github.com/cupcakepowernow).

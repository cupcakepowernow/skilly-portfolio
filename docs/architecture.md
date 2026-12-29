# Application architecture

Skilly is organized around two experiences: a learner interface for accessible instruction and a coach interface for structured support and documentation. A shared API coordinates data access and preserves the distinction between learning and observed performance.

## System overview

```mermaid
flowchart TD
    L["Learner"] --> UI["React + TypeScript learner experience"]
    C["Job coach"] --> CO["React + TypeScript coach experience"]
    UI --> API["Express application API"]
    CO --> API
    API --> DB[("SQLite data store")]
    API --> R["Report preparation and review"]
    R --> P["Audience-appropriate PDF"]
    API --> M["Media handling"]
```

The frontend uses Vite for its development and build workflow. The Node.js/Express backend supports the learner and coach workflows, structured data, and report preparation. SQLite provides persistence for the pilot.

## Learning and coaching flow

```mermaid
flowchart LR
    A["Select focus skills"] --> B["Learner practice"]
    B --> C["Learner-facing progress"]
    D["Workplace observation"] --> E["Coach documentation"]
    E --> F["Reviewed performance record"]
    F --> G["Approved report"]
```

The two paths serve different purposes. Practicing a lesson can show engagement and learning progress, but it is not evidence that a skill has been demonstrated independently on the job. Verified workplace performance depends on appropriate direct observation.

## Engineering and validation

The project includes Vitest tests and Playwright end-to-end browser tests, including desktop and mobile scenarios and axe-based automated accessibility checks. These tools help check behavior and surface accessibility issues; automated checks do not replace evaluation with actual users or qualified accessibility review.

The application is scoped to a local pilot. A production deployment would require additional operational, identity, security, and data-governance decisions.

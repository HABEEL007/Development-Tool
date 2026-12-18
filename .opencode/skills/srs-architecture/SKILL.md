---
name: srs-architecture
description: Use when writing software requirement specifications, architecture documents, or system design.
---

# Srs Architecture

## Rules
1. SRS sections: purpose, scope, stakeholders, definitions, functional requirements, non-functional requirements, constraints, assumptions, use cases, acceptance criteria.
2. Each requirement is unique-ID'd (FR-001), atomic, testable, and uses 'shall'.
3. Separate functional (what) from non-functional (performance, security, availability, usability).
4. Architecture doc: context diagram, component diagram, data model/ERD, sequence diagrams for key flows, tech stack with rationale, deployment view.
5. Use Mermaid for diagrams so they live in version control.
6. Record decisions as ADRs: context, decision, alternatives, consequences.
7. Trace requirements to components and tests.
8. State risks, open questions, and out-of-scope items explicitly.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.

# TAKT — development process

1. **Prototype first.** A clickable prototype is the reference for screens; changes are approved there before they reach the application.
2. **Specification and plan.** Each feature has a design document and a task plan in the repository.
3. **AI agents with roles.** Separate agent definitions for backend, frontend, test design, end-to-end testing, manual testing, security review, financial recalculation and final review.
4. **Test first.** Agents implement one task at a time from a brief, with tests.
5. **Independent checks.** Financial formulas are recalculated by a separate reviewing agent; audit reports are stored in the repository.
6. **Gate.** GitHub Actions runs tests, type check, lint, audit, spelling, a production-like build, browser tests and database tests.
7. **Records.** A handoff document, architecture and deployment documents, and a defect log.

History: 193 commits between 6 November and 21 December 2026; 182 are co-authored by Claude models.

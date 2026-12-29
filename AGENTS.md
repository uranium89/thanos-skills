# AGENTS.md

Instructions for AI coding agents. **Must** means required; **should** means default unless there is a documented reason. Apply each section only where the project has that area.

## General

### Follow the project's framework and stack
- Before writing code, identify the language, framework and tools from the project's manifests, configuration and existing code.
- Must follow the official conventions of that framework and the patterns already used in the project.
- Must use the project's existing libraries, build tools, linters and test setup.
- Must use APIs that match the installed versions.
- Must not add, replace or upgrade a framework or dependency without human approval.
- If a general best practice conflicts with a framework convention, follow the framework, unless it creates a security risk; then report it.
- If the project uses no framework, follow the language's standard conventions and the patterns in the existing code. Must not introduce a framework without human approval.
- If the project is empty or the language is unclear, ask before choosing a stack.

### Quality control
- Keep changes small and limited to the task.
- Run build, lint and tests, and report the actual results.
- Must not delete or weaken tests to make them pass.
- State the goal, scope and acceptance criteria before starting; ask if they are unclear.
- Read the relevant code before changing it.
- Must get human approval for new dependencies, schema changes and destructive commands.
- A human or separate reviewer agent must review changes before merge.

### Design
- Choose the simplest design that meets current requirements.
- Should favor composition over inheritance and inject dependencies.
- Keep each module focused on one responsibility.
- Record significant design decisions and their trade-offs.

## Backend
- Separate transport, business logic and data access.
- Define API contracts first, and version breaking changes.
- Validate all input at the boundary.
- Return consistent error formats without exposing internal details.
- Make retryable operations idempotent.
- Set timeouts on external calls; retry with backoff and a limit.
- Use structured logs with request IDs, and never log secrets or personal data.

## Frontend

### Frontend design
- Build small, reusable components and separate UI from data fetching.
- Keep state as local as possible; do not duplicate server data.
- Handle loading, empty, error and success states.
- Should use strict typing and shared design tokens.

### UI/UX
- Meet recognized accessibility standards: keyboard access, visible focus, sufficient contrast, labelled inputs.
- Design for small screens first, then scale up.
- Give immediate feedback for every action.
- Allow undo, or confirm before irreversible actions.
- Write error messages that say what happened and how to fix it.

## Database
- Model from the domain and access patterns; normalize first, denormalize only with evidence.
- Enforce integrity with keys, constraints and correct data types.
- Index for real queries, and check query plans.
- All schema changes must use versioned, reversible or forward-fixable migrations.
- Use transactions for multi-step writes.
- Back up automatically and test restores regularly.

## Performance
- Set measurable budgets (e.g. p95 latency, page load, bundle size).
- Measure and profile before optimizing.
- Paginate large results and avoid N+1 queries.
- Cache deliberately, with a defined expiry and invalidation rule.
- Move slow work to background queues.
- Load test critical paths before major releases.

## DevSecOps
- Threat model new features that handle sensitive data.
- Store secrets in a secrets manager, never in code.
- Apply least privilege to people, services and AI agents.
- CI must run tests, static analysis, dependency and secret scanning.
- Manage infrastructure as code.
- Deploy gradually, with a tested rollback plan.
- Monitor errors, latency and security events, with named owners for alerts.

## Definition of Done
- [ ] Acceptance criteria met
- [ ] Tests added and passing
- [ ] Review completed
- [ ] No known critical security issues
- [ ] Documentation updated
- [ ] Monitoring and rollback in place where relevant

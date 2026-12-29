# Software Engineering Best Practices

Rules for developers and AI coding agents. **Must** means required; **should** means default unless there is a documented reason.

## 1. General

### Design patterns
- Choose the simplest design that meets current requirements. Add a pattern only to solve a real, present problem.
- Should favor composition over inheritance, and inject dependencies instead of creating them inside business logic.
- Keep each module focused on one responsibility, with a small public interface.
- Record significant design choices as short Architecture Decision Records (context, decision, consequences).

### AI agent quality control
- Each task must state its goal, scope, constraints and acceptance criteria before work starts.
- Agents must read the relevant code and follow existing conventions before writing.
- Keep changes small and limited to the task.
- Agents must run build, lint, type checks and tests, and report the actual results, including failures.
- Agents must not delete or weaken tests to make them pass.
- New dependencies, schema changes and destructive commands require human approval.
- A human or a separate reviewer agent must review every change before merge.

## 2. Backend
- Separate transport, business logic and data access.
- Define API contracts first (e.g. OpenAPI), and version breaking changes.
- Validate all input at the boundary.
- Return consistent error formats without exposing internal details.
- Make retryable operations idempotent.
- Set timeouts on external calls; retry with backoff and a limit.
- Use structured logs with request IDs, and never log secrets or personal data.

## 3. Frontend

### Frontend design
- Build small, reusable components and separate UI from data fetching.
- Keep state as local as possible; do not duplicate server data.
- Handle loading, empty, error and success states.
- Should use strict typing and shared design tokens.

### UI/UX
- Meet WCAG 2.2 AA: keyboard access, visible focus, sufficient contrast, labelled inputs.
- Design for small screens first, then scale up.
- Give immediate feedback for every action.
- Allow undo, or confirm before irreversible actions.
- Write error messages that say what happened and how to fix it.

## 4. Database
- Model from the domain and access patterns; normalize first, denormalize only with evidence.
- Enforce integrity with keys, constraints and correct data types.
- Index for real queries, and check query plans.
- All schema changes must use versioned, reversible or forward-fixable migrations.
- Use transactions for multi-step writes.
- Back up automatically and test restores regularly.

## 5. Performance
- Set measurable budgets (e.g. p95 latency, page load, bundle size).
- Measure and profile before optimizing.
- Paginate large results and avoid N+1 queries.
- Cache deliberately, with a defined expiry and invalidation rule.
- Move slow work to background queues.
- Load test critical paths before major releases.

## 6. DevSecOps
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

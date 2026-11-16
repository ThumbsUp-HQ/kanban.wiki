# Clean-DB Testing and Governance Gates

## Overview

Software quality and security cannot be tested into a system as an afterthought. 👍kanban operates under a strict **Shift-Left Mandate**: all code must achieve and maintain a minimum of **95% automated test coverage**, zero compiler or linter warnings, sub-second test execution speeds, and verifiable CI/CD build proofs before merging.

To ensure tests execute rapidly while exercising real database constraints, 👍kanban implements an innovative **Clean-DB Testing Architecture** combining tmpfs PostgreSQL template instances with sub-millisecond transaction rollback isolation.

---

## Clean-DB Testing Architecture

Running comprehensive integration tests against a real relational database is typically slow, often leading teams to compromise with brittle in-memory SQLite mocks. SQLite cannot test PostgreSQL-specific features like `FORCE ROW LEVEL SECURITY`, `ltree` hierarchies, `pgvector`, or JSONB index operators.

👍kanban eliminates this compromise:

```
[ Pre-Test Suite Initialization ]
               |
               v
+---------------------------------------------------------------+
|             Template Database Provisioning                    |
| - Boots PostgreSQL on RAM-backed tmpfs mount                  |
| - Runs all Alembic schema migrations via kanban_migrator      |
| - Freezes template database 'kanban_template'                 |
+---------------------------------------------------------------+
               |
               v (Per Test Function / Fixture)
+---------------------------------------------------------------+
|               Sub-Millisecond SAVEPOINT Isolation             |
| - Opens connection to template database                       |
| - Begins transaction and creates SAVEPOINT 'test_isolation'   |
| - Drops role to 'kanban_app' with FORCE RLS active            |
+---------------------------------------------------------------+
               |
               v (Test executes assertions)
+---------------------------------------------------------------+
|                Zero-Disk Rollback Cleanup                     |
| - Executes ROLLBACK TO SAVEPOINT 'test_isolation'             |
| - Complete database reset in under 1 millisecond              |
| - Leaves database 100% clean for subsequent parallel tests    |
+---------------------------------------------------------------+
```

### Key Performance Metrics
- **Sub-Millisecond Cleanup:** Resetting the database state takes less than 0.8 milliseconds per test.
- **Full Parallelism:** Test suites execute across all available CPU cores using `pytest -n auto` without database collision.
- **Hardware-Level Fidelity:** Tests execute against authentic PostgreSQL 16 binaries, testing real RLS policies and table locks.

---

## The Role Isolation Invariant (`KANBA-162`)

A common testing hazard occurs when tests execute queries as a database superuser, inadvertently bypassing Row-Level Security policies.

To prevent this, test fixtures enforce the `KANBA-162` invariant:
1. **Privileged Setup:** Fixtures provision bootstrap organizations, workspaces, and system configurations under `kanban_migrator` authority.
2. **Mandatory Privilege Drop:** Before invoking test logic or application handlers, the fixture explicitly executes:
   ```sql
   SET LOCAL ROLE kanban_app;
   SET LOCAL app.current_principal_id = :test_user_id;
   ```
3. **Hardware Enforcement:** The `kanban_app` role cannot bypass RLS. Every assertion validates the exact security boundaries encountered by live production users.

---

## Deterministic AI Testing and Pluggable Fixtures

Autonomous agent interactions are verified without external network calls or token expenditure:
- **`FixtureLLMProvider`:** Intercepts agent LLM calls and returns deterministic, recorded response payloads.
- **`FixtureCLIRunner`:** Simulates CLI pipe harnesses (`agy -p`, `codex -p`), validating that input schemas match expected JSON structures.
- **Failure Injection:** Simulates transient network partitions, HTTP 429 rate limits, and malformed completions to ensure graceful degradation.

---

## Continuous Governance and CI/CD Gates

The development pipeline enforces non-bypassable quality and security gates:

| Governance Gate | Verification Command | Enforcement Policy |
| :--- | :--- | :--- |
| **Code Coverage Gate** | `pytest --cov=kanban --cov=database --cov=mcp --cov=agent` | Strictly fails if coverage falls below 95%. |
| **RLS Policy Audit** | `pytest database/tests/test_p1_14_rls_*.py` | Validates 100% table coverage and zero-context fail-closed behavior. |
| **Typography Gate** | `python3 scripts/check_no_dashes.py --all` | Rejects any forbidden Unicode em-dash or en-dash characters. |
| **Forensic QA Gate** | Multi-agent passive audit (`reality-checker`) | Mandates verifiable test logs and annotated visual screenshots. |
| **CI/CD Guardrail** | Dash CI/CD integration (`https://dash.hackedyour.info`) | Automated status monitoring, build log collection, and emergency halt on broken builds. |

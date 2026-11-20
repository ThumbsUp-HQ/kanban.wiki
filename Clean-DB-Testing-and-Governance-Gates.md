# [Architectural] Clean-DB Testing and Governance Gates

## Overview

Software quality and security cannot be tested into a system as an afterthought. 👍kanban operates under a strict **Shift-Left Mandate**: all code must achieve and maintain a minimum of **95% automated test coverage**, zero compiler or linter warnings, sub-second test execution speeds, and verifiable CI/CD build proofs before merging.

To ensure tests execute rapidly while exercising real database constraints, 👍kanban implements an innovative **Clean-DB Testing Architecture** combining tmpfs PostgreSQL template instances with sub-millisecond transaction rollback isolation.

---

## Clean-DB Testing Architecture

Running comprehensive integration tests against a real relational database is typically slow, often leading teams to compromise with brittle in-memory SQLite mocks. SQLite cannot test PostgreSQL-specific features like `FORCE ROW LEVEL SECURITY`, `ltree` hierarchies, `pgvector`, or JSONB index operators.

👍kanban eliminates this compromise:

```mermaid
flowchart TD
    Init["Pre-Test Suite Initialization"] --> Template["Template Database Provisioning<br/>- Boots PostgreSQL on RAM-backed tmpfs mount<br/>- Runs all Alembic migrations via kanban_migrator<br/>- Freezes template database 'kanban_template'"]
    Template --> Savepoint["Sub-Millisecond SAVEPOINT Isolation<br/>- Opens connection to template DB<br/>- Begins TX & creates SAVEPOINT 'test_isolation'<br/>- Drops role to 'kanban_app' with FORCE RLS active"]
    Savepoint --> Assert["Test Execution & Assertions<br/>- Full RLS enforcement<br/>- Sub-millisecond execution"]
    Assert --> Rollback["Zero-Disk Rollback Cleanup<br/>- Executes ROLLBACK TO SAVEPOINT 'test_isolation'<br/>- Complete database reset in <1ms<br/>- Leaves DB 100% clean for next test"]
```

![Standalone Status and Runtime Health Diagnostics](images/04-standalone-status-panel.png)

### Key Performance Metrics
- **Sub-Millisecond Cleanup:** Resetting the database state takes less than 0.8 milliseconds per test.
- **Full Parallelism:** Test suites execute across all available CPU cores using `pytest -n auto` without database collision.
- **Hardware-Level Fidelity:** Tests execute against authentic PostgreSQL 16 binaries, testing real RLS policies and table locks.

---

## The Role Isolation Invariant (`KANBA-162`)

```mermaid
sequenceDiagram
    autonumber
    participant Runner as Pytest Test Runner
    participant Fixture as Clean-DB Fixture
    participant PG as PostgreSQL Engine (FORCE RLS)

    Runner->>Fixture: Start Test Case
    Fixture->>PG: BEGIN TRANSACTION & SAVEPOINT test_isolation
    Fixture->>PG: SET ROLE kanban_migrator (Superuser Privileges)
    Fixture->>PG: Provision Workspace & Seed Records
    Fixture->>PG: SET LOCAL ROLE kanban_app (Privilege Drop!)
    Fixture->>PG: SET LOCAL app.current_principal_id = :test_user_id
    Runner->>PG: Execute Test Queries & Application Logic
    PG-->>Runner: Enforce Strict RLS (No Bypass Permitted)
    Runner->>Fixture: Test Assertions Completed
    Fixture->>PG: ROLLBACK TO SAVEPOINT test_isolation (<1ms)
    PG-->>Fixture: Database Returned to Pristine State
```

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

![System Settings and Governance Diagnostics](images/26-system-settings.png)

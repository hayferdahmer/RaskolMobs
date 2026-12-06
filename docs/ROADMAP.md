# План реализации RaskolMobs

**Статус:** план основан на утверждённой архитектуре; сроки и производительность не обещаются до измерений.

## Этап 0 — Архитектура и разведка (текущий)

- [x] Проверить состояние репозитория RaskolMobs.
- [x] Зафиксировать Paper 26.2 + Java 25.
- [x] Сверить публичный API RaskolClasses и описать пробелы.
- [x] Проверить только публичные документы RaskolNPC; не менять его репозиторий.
- [x] Зафиксировать решения №1–31.
- [x] Сформировать согласованную базовую редакцию ТЗ.
- [ ] Получить/сверить полный оригинал ТЗ 1.0, если он отличается от требований, доступных в проектном контексте.
- [ ] Закрыть открытые решения и API requests.

## Этап 1 — Build baseline и качество

- Maven project на Java 25 и Paper API 26.2.
- plugin descriptor, lifecycle bootstrap, dependency/capability discovery.
- CI: compile, tests, static analysis, formatting check без auto-commit formatter.
- reproducible build metadata и dependency pinning.
- Smoke test на Paper 26.2.

## Этап 2 — Core domain и persistence

- Logical RaskolMob identity и Entity bridge.
- PostgreSQL schema/migrations и repository contracts.
- Redis adapter с no-cache degradation.
- PDC metadata.
- checkpoint, reconciliation, duplicate protection, crash recovery.

## Этап 3 — Definitions и configuration platform

- Versioned mob definitions.
- YAML schema, inheritance/reference validation.
- atomic hot reload/rollback.
- content-pack IDs/namespaces/versioning.
- examples and selftest.

## Этап 4 — Lifecycle и spawning

- spawn manager, manual/zone spawners.
- PERSIST/DESPAWN/RESPAWN.
- death/remove/unload separation.
- idempotent death and reward handoff.

## Этап 5 — Combat integration foundation

- До реализации — согласованный публичный RaskolClasses combat API.
- adapter contract and compatibility tests.
- damage schools, resistances, attributes, CC.
- no vanilla combat fallback.
- DoT/effects after corresponding API contracts.

## Этап 6 — Skills and AI

- typed mechanics registry and Skill Engine.
- scheduler/event triggers and budgets.
- State Machine, Utility AI, Behavior Trees.
- perception and threat.
- faction/reputation staged rollout.

## Этап 7 — Boss, loot and equipment

- Boss Controller/phases/checkpoints.
- Drop Table Engine and contribution tracking.
- Equipment Engine and stat integration.
- reward idempotency and recovery.

## Этап 8 — Zones, visuals and integrations

- native zones, Zone Provider.
- vanilla visual/telegraph baseline.
- Model Provider.
- external adapters only after API/version verification.
- NPC adapter only when RaskolNPC publishes supported contract.

## Этап 9 — Admin Platform and Mob Editor

- permissions, commands, audit, diagnostics.
- in-game Mob Editor for mob definitions.
- staged validation and atomic activation.
- test mode and safe operations.
- additional visual graph editors only after separate specification.

## Этап 10 — Observability and release hardening

- finalize decision #32.
- metrics, profiler, tracing/diagnostics and load tests according to approved design.
- Paper 26.2 soak tests, persistence failure drills, API compatibility and release runbook.
- performance goals accepted only with measured evidence.

## Definition of Done

A subsystem is done only when its public contract and failure behavior are documented, tests cover normal and failure paths, CI passes, runtime behavior has been tested on Paper 26.2 + Java 25 where applicable, diagnostics are available, and no unapproved architecture/balance changes are introduced.

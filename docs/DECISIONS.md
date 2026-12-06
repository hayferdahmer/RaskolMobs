# Реестр архитектурных решений RaskolMobs

**Статус:** решения владельца проекта №1–31 зафиксированы.  
**Платформа:** Paper 26.2 + Java 25.

Этот реестр — источник истины. Рекомендации ассистента, которые владелец не выбирал, не считаются утверждёнными. Изменения решений оформляются новым ADR, а не молча переписываются.

| № | Область | Выбор | Зафиксированное решение |
|---:|---|:---:|---|
| 1 | Entity architecture | B | Hybrid: vanilla Entity — физическое представление; RaskolMob — логическая сущность; стабильный instanceId переживает пересоздание Entity. |
| 2 | AI architecture | B | Hybrid AI: тактика RaskolMobs, vanilla AI/pathfinding — физическое перемещение и базовые действия. |
| 3 | AI decision model | D | State Machine + Utility AI + Behavior Trees + отдельный Boss Phase Controller. |
| 4 | Storage | C | PostgreSQL source of truth + Redis cache/transient coordination + PDC metadata. |
| 5 | Persistence policy | B | Intelligent Checkpoints: постоянное состояние + важные gameplay checkpoints; transient AI/navigation не сохраняются. |
| 6 | Skill system | B | Typed declarative Skill Engine: YAML definition, зарегистрированные Java mechanics, строгая валидация, без произвольного кода. |
| 7 | Skill execution | B | Event-driven + scheduler; бюджеты, лимит цепочек, защита от рекурсии и lifecycle cancellation. |
| 8 | RaskolClasses integration | A | Обязательная интеграция; combat authoritative через публичные контракты RaskolClasses; без vanilla combat fallback. |
| 9 | Configuration management | B | Versioned hot reload, staged validation, atomic activation/rollback; существующие экземпляры сохраняют свою config version. |
| 10 | Factions | D | Фракции + репутация игрока + индивидуальная память моба; precedence rules и поэтапная реализация. |
| 11 | Mob levels | A | Уровень определяется зоной при spawn; override определения; самопроизвольно не меняется при переходе между зонами. |
| 12 | Loot policy | D | Обычные: first_hit; элитные: персональный лут участникам; боссы: персональный лут с минимальным вкладом; per-mob override. |
| 13 | Spawner architecture | D | Ручные спавнеры + автоматический spawn зон под единым Spawn Manager. |
| 14 | Chunk unload lifecycle | D | Настраиваемые PERSIST / DESPAWN / RESPAWN; unload не является смертью; восстановление без дубликатов. |
| 15 | Zones | D | Native zones + Zone Provider API для внешних адаптеров; геометрия и правила отделены от интеграций. |
| 16 | Threat System | D | Threat Table + Target Priority; угрозу считает подсистема, решение о цели принимает AI. |
| 17 | RaskolNPC integration | D | Расширяемый NPC Adapter; только доступные публичные возможности; никаких изменений/внутреннего API RaskolNPC. |
| 18 | Visual representation | D | Model Provider API; vanilla visuals работают самостоятельно; сторонние модели — опциональные адаптеры. |
| 19 | Boss system | D | Boss — полноценный RaskolMob с отдельным Boss Controller, общей инфраструктурой AI/combat/threat/skills. |
| 20 | Attribute scaling | D | Гибрид: base attributes + configurable formulas + level/range tables + individual modifiers; фиксированный порядок. |
| 21 | Damage schools/resistances | D | Damage School + Resistance Engine с typed modifiers и интеграцией через RaskolClasses. |
| 22 | Crowd Control | D | Control Effect Engine: типы CC, duration/strength, resistance/immunity/dispels и DR. |
| 23 | Animations/telegraphs | D | Telegraph & Animation API; vanilla baseline + external providers; телеграф не определяет урон. |
| 24 | Perception & Aggro | D | Multi-level Perception Engine; результаты идут в Threat System и AI Controller. |
| 25 | Death & respawn | D | Unified Lifecycle System: Death Handler, Reward Processor, Spawn Manager; idempotency и crash recovery. |
| 26 | Drop tables | D | Extensible Drop Table Engine: weighted/conditional/group/guaranteed drops, inheritance, modifiers, anti-duplicate issuance. |
| 27 | Equipment | D | Extensible Equipment Engine: slots, sets, random generation, rarity, stats, visuals and loot integration. |
| 28 | DB failure resilience | D | PostgreSQL обязателен для durable operations; Redis может отключаться с safe no-cache mode; при отказе PostgreSQL блокируются durable commits, уже загруженные мобы работают только на подтверждённом состоянии. |
| 29 | Public API | D | Multi-level API Platform: Java API, Event API, Integration API, subsystem contracts, async contracts, API versioning. |
| 30 | Event System | D | Расширяемая Event Platform: typed Event Bus, Paper events bridge, priorities, cancellable/non-cancellable, sync/async contracts, error isolation, diagnostics. |
| 31 | Admin & Command System | D | Расширяемая Admin Platform: commands, diagnostics, permissions, audit, safe config editing, test modes, modular GUI. Встроенный Mob Editor входит в направление Admin Platform. |

## Важные уточнения

- Решения №8 и №17 задают архитектурные требования, но не доказывают, что нужные контракты уже предоставлены соседними плагинами. Реализация зависит от проверки реальных API.
- Решение №31 включает GUI-инструменты и Mob Editor на уровне архитектурного направления. Полная спецификация редактора (экраны, draft/publish, сложные визуальные графы) ещё должна быть детализирована.
- Выбор №32 (Monitoring & Performance System) ещё не утверждён. Рекомендация D не является решением владельца.
- Исходный ТЗ использовал структурный YAML как базовый формат навыков; компактный MythicMobs-style syntax и конвертер остаются отдельными этапами, не частью утверждённого ядра.

## Изменение решений

Для каждого изменения:
1. создать ADR с контекстом, вариантами и последствиями;
2. получить явное подтверждение владельца;
3. обновить этот реестр и связанные документы;
4. указать миграцию/совместимость, если решение уже влияет на данные или API.

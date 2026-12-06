# Открытые решения и блокирующие вопросы

Документ намеренно отделяет утверждённые решения от рекомендаций и технических вопросов, для которых пока нет подтверждённого ответа.

## OD-001 — Monitoring & Performance System (следующий вопрос №32)

**Статус:** ожидает выбора владельца.  
Предлагались A (базовые метрики), B (профилирование подсистем), C (мониторинг + автоматическая оптимизация), D (Observability Platform). Рекомендация D не утверждена. До выбора фиксируются только обязательные измерения и тестирование; нельзя проектировать адаптивную оптимизацию как утверждённую функцию.

## OD-002 — RaskolClasses combat execution API

**Статус:** блокирует полноценную реализацию боевой интеграции.  
Подтверждены CombatProfile, CombatProfileRegistry, EntityLevelProvider и ItemsApi. Не подтверждён полный публичный контракт выполнения урона/DoT/CC в обе стороны. Требуется отдельный API request и согласование с владельцем RaskolClasses. До этого combat actions, зависящие от отсутствующего API, блокируются; vanilla fallback запрещён.

## OD-003 — RaskolNPC public adapter contract

**Статус:** ожидание публичного API другого проекта.  
Нельзя предполагать наличие методов. RaskolMobs поддерживает только порт/адаптер и включает возможности после публикации и проверки контрактов. Репозиторий RaskolNPC не изменять.

## OD-004 — PostgreSQL/Redis operational environment

**Статус:** требуется инфраструктурная проверка.  
Нужно подтвердить серверы/версии, сеть, TLS/auth, backup/restore, connection pool limits, maintenance and monitoring. Секреты не помещать в Git.

## OD-005 — Transaction, outbox and idempotency design

**Статус:** требуется детальное решение.  
Определить транзакционные границы для spawn, death, loot issuance, reward delivery, checkpoint and chunk restore. Утверждённое требование — отсутствие дублирования/потери подтверждённых эффектов; конкретная реализация (outbox, ledger, idempotency keys, reconciliation) ещё не выбрана.

## OD-006 — Mob Editor interaction model

**Статус:** базовая функция входит в Admin Platform; UX детализация открыта.  
Нужно определить permission model, editor sessions, drafts, validation feedback, publish/rollback, concurrent editing, preview/test spawn and safe runtime activation. Не считать утверждённым полноценный графический Behavior Tree/Skill visual editor.

## OD-007 — Original specification reconciliation

**Статус:** ожидает полной копии ТЗ 1.0.  
Известно, что оригинал был 362 строки; полный файл не найден в репозитории и не был доступен при текущей разведке. Текущая редакция сохраняет известные требования из проектного контекста. При предоставлении исходника выполнить построчную сверку, не удаляя требований без решения владельца.

## OD-008 — Build descriptor and dependency loading

**Статус:** перед build baseline.  
Проверить Paper 26.2 plugin model, выбор paper-plugin.yml vs plugin.yml, зависимость RaskolClasses и поведение старта при недоступном обязательном combat provider. Зафиксировать exact Paper API artifact and Maven plugins. Не копировать descriptor соседнего проекта автоматически.

## OD-009 — Economy / external reward providers

**Статус:** не выбран.  
Определить, нужен ли RaskolVault/Vault или собственный reward port для валютных наград, и какие транзакционные гарантии требуются.

## OD-010 — Content pack distribution and trust

**Статус:** требуется решение.  
Определить локальные пакеты, namespaces, dependency graph, signatures/trust, version compatibility and rollback. Не допускать исполняемого кода из пакетов.

## OD-011 — Full original plugin requirements

**Статус:** требуется сверка по исходному ТЗ.  
Проверить дополнительные требования исходника: команды, permissions, placeholders, debug/profiler, selftest, sample packs, docs, security and CI; уточнить приоритеты P0/P1/P2 и acceptance criteria.

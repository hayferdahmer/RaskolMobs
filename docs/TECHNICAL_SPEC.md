# Техническое задание RaskolMobs

**Редакция:** 1.1 — согласование с утверждёнными архитектурными решениями №1–31.  
**Статус:** архитектурно согласованная базовая редакция; отдельные контракты и открытые решения перечислены в конце.  
**Целевая платформа:** Paper 26.2 + Java 25.

## 1. Назначение

RaskolMobs — самостоятельный плагин для создания и управления RPG-мобами сервера «РАСКОЛ | ДВЕ КОРОНЫ». Он предоставляет систему определений мобов, уровней, атрибутов, AI, навыков, боевых взаимодействий, фракций, угрозы, спавна, зон, боссов, наград, экипировки, persistence, администрирования и API для других плагинов.

## 2. Обязательная платформа

- Paper 26.2; более ранние версии не входят в заявленную совместимость.
- Java 25 (JDK 25 для сборки и runtime).
- Paper API должен быть зафиксирован конкретным проверенным артефактом в Maven после создания build baseline.
- Дескриптор плагина должен указывать api-version 26.2 и соответствовать выбранному Paper plugin model. Выбор `plugin.yml` или `paper-plugin.yml` проверяется на реальном lifecycle/dependency поведении Paper 26.2 до фиксации.
- Никаких предположений о наличии API только по старым Bukkit/Paper примерам.

## 3. Сущности и определения

Каждый тип моба имеет уникальный `mobTypeId` и версию определения. Каждый экземпляр имеет постоянный `instanceId`. Физическая Entity имеет `entityId`. Определения и runtime state разделены.

Определение содержит, по мере поддержки подсистемами:
- identity, display name, description, category/tags;
- base attributes, level policy and scaling;
- AI/state profile, perception, target priorities;
- faction and reputation policy;
- skills and mechanics;
- damage schools, resistances, CC profile;
- equipment and visual profile;
- loot/reward policy;
- spawn/zone/lifecycle policy;
- persistence/checkpoint policy.

## 4. Уровни и атрибуты

Уровень назначается при spawn на основании диапазона зоны, если определение не задаёт fixed level или собственный range. При переходе между зонами уровень автоматически не меняется. Источник и значение уровня сохраняются.

Attribute Engine поддерживает базовые значения, формулы роста, таблицы overrides по уровням/диапазонам и индивидуальные модификаторы. Порядок применения фиксирован: base → formula → override → modifiers. Формулы и коэффициенты являются настройками баланса и не должны самовольно меняться при архитектурной реализации.

## 5. AI, восприятие и угроза

AI сочетает State Machine, Utility AI, Behavior Trees и Boss Phase Controller. Perception Engine определяет видимость, расстояние, звук, обнаружение скрытности, потерю и повторное получение цели, провокации. Threat Table хранит вклад целей от урона, лечения и настроенных механик. Выбор цели учитывает угрозу, дистанцию, доступность и приоритеты. Правила переключения и boss threat policy настраиваются.

## 6. Фракции и репутация

Поддерживаются отношения allied/neutral/enemy. Репутация игрока меняется от игровых действий. Индивидуальная память моба хранит значимые события с TTL, лимитами и уровнями детализации. Индивидуальная реакция не может произвольно отменять глобальные отношения/правила. Этапы: базовые отношения → репутация → индивидуальная память.

## 7. Навыки

Структурный YAML — базовый авторский формат. Навык описывает triggers, conditions, typed steps/actions и параметры. Java engine запускает только зарегистрированные mechanics с контрактами inputs/result/errors. Невалидный навык не активируется. Произвольный код из YAML запрещён. Формат и реестр mechanics версионируются.

Выполнение event-driven + scheduler. Обязательны cooldown, таймеры, лимит действий за цикл, максимальная глубина цепочки, защита от рекурсии и корректная отмена при смерти/despawn/unload.

## 8. Combat, damage schools и CC

RaskolClasses является авторитетным боевым слоем для взаимодействий мобов с игроками и игроков с мобами. Урон, DoT, CC и иные боевые эффекты должны проходить через согласованные публичные контракты RaskolClasses, включая сопротивления, модификаторы и правила разрешения боя. Запрещён обход этих контрактов ванильным fallback. Если контракт недоступен, соответствующее боевое действие блокируется безопасно.

Damage School & Resistance Engine предоставляет типизированные школы, resistances, vulnerabilities, immunities, absorption и modifiers. Control Effect Engine поддерживает typed CC, duration, strength, categories, resistances, immunity, dispels and diminishing returns. Точные контракты с RaskolClasses должны быть согласованы отдельно; см. INTEGRATION_CONTRACTS.md.

## 9. Спавн, зоны и жизненный цикл

Native Zone Engine работает без внешних плагинов. Zone Provider API изолирует адаптеры WorldGuard и RaskolZones. Геометрия и игровые правила не зависят от интеграций. При недоступности внешнего provider native zones продолжают работать.

Spawn Manager управляет ручными спавнерами и автоматическим spawn зон. Учитываются лимиты, интервалы, расписания, условия, нагрузка, persisted/unloaded instances и duplicate prevention.

Chunk unload policy: PERSIST, DESPAWN или RESPAWN настраивается по типу моба. PERSIST восстанавливает тот же instanceId и последний checkpoint. DESPAWN не должен воскресать после рестарта. RESPAWN подчиняется spawn policy. Chunk unload не запускает death/reward.

Death Handler, Reward Processor и Spawn Manager — разные владельцы ответственности. Death/reward transitions идемпотентны и восстанавливаемы после crash.

## 10. Боссы

Босс является обычной RaskolMob сущностью со специальным Boss Controller. Он использует общие AI, threat, combat, skills, attributes, lifecycle и reward services. Boss Controller отвечает за фазы, переходы и фазовые механики. Сложные последовательности могут использовать Behavior Trees и Skill Engine. Поддерживаются checkpoint/recovery боя и отдельные правила вкладов/наград.

## 11. Награды и дроп

Drop Table Engine поддерживает weighted tables, conditional rules, reward groups, guaranteed drops, quantity ranges, rarity, independent rolls, modifiers, reuse, inheritance and overrides. Генерация результата отделена от распределения/выдачи.

Политика по умолчанию:
- обычный моб — first_hit;
- элитный — персональная награда участникам, удовлетворяющим условиям участия;
- босс — персональная награда при минимальном пороге вклада;
- per-mob overrides разрешены.

Вклад может включать урон и другие значимые действия, если они явно предусмотрены правилами. AFK/не участвующие не получают награду автоматически. Выдача защищается от дублирования после сбоев.

## 12. Экипировка и визуальное представление

Equipment Engine поддерживает slots, fixed sets, random generation, conditions, levels, rarity, weapons, armor, accessories and special items. Статы проходят через Attribute Engine; visuals — через Model Provider API; экипировка может влиять на loot tables. Definition sets отделены от runtime state.

Vanilla visual baseline обязателен. Model Provider API позволяет опциональные адаптеры ModelEngine/LibsDisguises после проверки совместимости. Telegraph & Animation API синхронизирует cast/preparation, impact, duration and cancellation с Skill Engine. Поддерживаются circle/cone/line/arbitrary area warnings. Визуальный телеграф не определяет боевой результат.

## 13. Администрирование и Mob Editor

Admin Platform включает команды, permissions, diagnostics, audit, safe config editing, test modes and modular GUI.

Встроенный Mob Editor позволяет администраторам создавать и редактировать определения мобов непосредственно в Minecraft. Базовые разделы: identity, levels/attributes, AI profile, perception/threat policy, faction, skills, damage/CC profiles, equipment, visual provider, loot, spawn and lifecycle. Сохранение идёт через staged validation и atomic config activation. Редактор не должен напрямую менять runtime state активного моба без отдельной операции/политики.

Подробные UX-макеты, draft/publish, сложный графический Behavior Tree editor и визуальный конструктор цепочек навыков требуют отдельной спецификации. Они не считаются автоматически утверждёнными.

## 14. API и события

Public API Platform предоставляет Java API, Event API, Integration API, subsystem contracts, async operations and versioning. Публичные контракты не раскрывают внутренние классы.

Event Platform использует typed Event Bus и Paper event bridge, приоритеты, cancellable/non-cancellable events, sync/async contracts, фильтрацию, subscription lifecycle, error isolation and diagnostics. Боевые события имеют строгий документированный порядок и правила отмены.

## 15. Конфигурации и content packs

Конфигурации версионируются. Reload выполняется через staging, строгую валидацию, атомарную активацию и rollback. Новые экземпляры получают новую config version; существующие остаются на своей версии до отдельной миграции.

Content packs должны иметь идентификатор, версию, зависимости/совместимость, namespace и проверку конфликтов ID. Точный формат публикации и доверия content packs уточняется в отдельном решении.

## 16. Хранение и транзакционная безопасность

PostgreSQL — долговременный источник истины. Redis — кэш/временная координация, не единственная копия критических данных. PDC хранит Entity metadata. DB/Redis I/O выполняется асинхронно; Bukkit/Paper операции — в валидном серверном контексте.

Схемы версионируются и мигрируются. Нужны batch persistence, duplicate UUID protection, crash recovery, reconciliation между PostgreSQL/Redis/PDC. Выдача лута, spawn/respawn и другие side effects должны использовать транзакционные границы, idempotency keys и/или outbox-подобную гарантию после проектирования конкретной схемы. Конкретный механизм нельзя считать утверждённым до отдельного ADR.

При PostgreSQL outage durable operations fail closed; Redis outage допускает safe no-cache mode. См. архитектуру и решение №28.

## 17. Производительность и тестирование

Нужны unit, integration, Paper runtime, persistence recovery, API compatibility, config validation, load and soak tests. Измерять:
- active/logical/physical mob counts;
- AI decision and pathfinding costs;
- skill/event execution time and queue depth;
- combat adapter latency/errors;
- DB/Redis latency, queue depth and recovery;
- spawn/reward throughput and duplicate prevention;
- per-subsystem tick budget and worst-case spikes.

Числа из исходного ТЗ (500 мобов, 5 ms average, 15 ms peak) — цели для benchmark, а не обещание. Требуется воспроизводимый профиль нагрузки на Paper 26.2. Архитектура Observability ещё ожидает решения №32.

## 18. Безопасность и права

Конфиги — недоверенный ввод. Нужны строгие schema validation, limits, ID/reference checks, allowlist mechanics, защита от циклического inheritance, permission checks на момент операции, аудит опасных действий и подтверждение destructive actions. Нельзя выполнять произвольный код из content.

## 19. Критерии готовности

Функция считается готовой, если:
- реализована в соответствии с документированным контрактом;
- покрыта unit/integration tests;
- проверена на Paper 26.2 + Java 25 для runtime-функций;
- обработаны отказ, отмена, unload, смерть и shutdown сценарии;
- доказано отсутствие duplicate side effects;
- конфигурация/миграции/permissions/API docs обновлены;
- есть diagnostics и понятный failure report;
- CI проходит без автоматического изменения файлов formatter'ом.

Нельзя заявлять «работает» без фактического запуска тестов/плагина.

## 20. Открытые вопросы

См. [OPEN_DECISIONS.md](OPEN_DECISIONS.md). Среди них: Observability (#32), точный публичный combat API RaskolClasses, публичный контракт RaskolNPC, конкретная инфраструктура PostgreSQL/Redis, transactional/outbox design, economy integration, final build/plugin descriptor, GUI-editor interaction model and content-pack trust.

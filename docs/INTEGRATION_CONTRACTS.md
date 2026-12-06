# Контракты интеграций RaskolMobs

**Статус:** предварительная разведка публичных документов/контрактов. Проверенные факты отделены от требований, которые ещё нельзя реализовать.

## 1. RaskolClasses

**Проверенная версия исходников:** ветка `main`, commit `dc72268358c5dacbf9ed873a4d02949d7c946205` (проверка 2026-12-07).  
**Build baseline в pom.xml:** Java release 25; Paper API `26.2.build.135-stable`; Maven.  
**Дескриптор:** `api-version: '26.2'`; softdepend список не содержит RaskolMobs.

README RaskolClasses прямо перечисляет API, предназначенный для RaskolMobs:
- `dev.raskol.classes.api.items.ItemsApi`
- `dev.raskol.classes.api.combat.CombatProfileRegistry`
- `dev.raskol.classes.api.combat.CombatProfile`
- `dev.raskol.classes.api.combat.EntityLevelProvider`

Подтверждённые контракты:
- `CombatProfile` — immutable record с level, attackDamage, damageWeights, penetration, resistances, school resistances, immunities, vulnerabilities, crit, CC resistance/immunities, reflect и armor stats. Конструктор валидирует диапазоны.
- `CombatProfileRegistry` — `register(UUID entityId, CombatProfile profile)`, `unregister(UUID entityId)`, `profileOf(UUID entityId)`.
- `EntityLevelProvider` — `int levelOf(Entity entity)`.
- Главный класс `RaskolClasses` предоставляет getters `getCombatProfiles()`, `getEntityLevelProvider()`, `getItemsApi()` и setter `setEntityLevelProvider(EntityLevelProvider)`.
- `RaskolClassesApi.API_VERSION` сейчас равен 1.
- `CombatProfileLifecycleListener` удаляет профиль по EntityDeathEvent; в исходном комментарии отдельно отмечено, что chunk unload не должен удалять профиль. При resurrect интеграция должна зарегистрировать профиль повторно.

**Критический пробел:** доступные контракты профиля/уровня/предметов сами по себе не предоставляют полноценного публичного API для выполнения всего требуемого combat pipeline RaskolMobs: расчёта и применения урона в обе стороны, DoT, CC, отмены/порядка боевых операций и полного набора combat effects. Внутренние `CombatService`, `ResistService` и прочие классы не должны считаться стабильным публичным API только потому, что доступны через getters. Требуется отдельный согласованный публичный Combat Integration API в RaskolClasses.

Следствие решения №8:
- RaskolMobs не реализует combat fallback на Bukkit vanilla damage.
- Боевые функции, которым нужен отсутствующий контракт, остаются заблокированными до появления/подтверждения API.
- Нужно подготовить API request/spec для RaskolClasses и согласовать его с владельцем; никаких неподтверждённых методов в коде не вызывать.

Способ discovery/доступа к API (plugin instance/getter, ServicesManager или иной механизм), classloader compatibility и порядок загрузки должны быть зафиксированы после отдельной проверки на Paper 26.2. Не предполагать ServicesManager registration, если она не подтверждена исходниками.

## 2. RaskolNPC

**Репозиторий:** `cryandprixlop/RaskolNPC`. Проверялись только публичные README, architecture document и plugin descriptor для понимания заявленных интеграционных границ. Это не аудит и не code review репозитория.

Публичные документы описывают RaskolNPC как ранний проект архитектуры; интеграция с RaskolClasses должна использовать фактический публичный API. README не заявляет готовый публичный API для RaskolMobs. Plugin descriptor указывает Paper 26.2 и Java 25 target, softdepend Towny; RaskolMobs не объявлен.

Вывод:
- RaskolMobs проектирует extensible NPC Adapter port.
- Нельзя предполагать, что RaskolNPC предоставляет NPC discovery, combat, target, faction или lifecycle API.
- Возможности адаптера включаются только после документированного подтверждения соответствующих публичных контрактов.
- Никаких изменений, commits, PR, fixes, audits или code reviews в RaskolNPC. Запрет владельца проекта сохраняется.

## 3. Остальные интеграции

WorldGuard, RaskolZones, ModelEngine, LibsDisguises, PlaceholderAPI, Vault и прочие интеграции реализуются только отдельными adapters. До реализации нужно проверить:
- конкретную версию на сервере;
- публичные API и их совместимость с Paper 26.2 / Java 25;
- load/dependency semantics;
- capability detection;
- safe behavior при отсутствии или ошибке provider.

Не импортировать внутренние классы сторонних плагинов и не предполагать наличие методов по сторонним туториалам.

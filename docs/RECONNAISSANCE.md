# S0 — Отчёт разведки RaskolMobs

**Дата:** 2026-12-07  
**Метод:** read-only проверка публичного GitHub состояния и выбранных публичных документов соседних проектов.  
**Целевая платформа:** Paper 26.2 + Java 25.

## 1. RaskolMobs

Репозиторий: `hayferdahmer/RaskolMobs`  
Default branch: `main`  
До этой документационной ветки:
- единственная ветка — `main`;
- единственный commit — initial commit `1761582df94177780ebb1a50c517cfae8c9c88ba`;
- единственный файл — `README.md` (12 bytes, только `# RaskolMobs`);
- нет source code, build file, docs, CI workflows, tests или ADR.

Следовательно, архитектурные решения из проектного обсуждения ранее не были сохранены в GitHub документации.

## 2. RaskolClasses — проверенные факты

Репозиторий: `hayferdahmer/RaskolClasses`, branch `main`, проверенный commit `dc72268358c5dacbf9ed873a4d02949d7c946205`.

Из `pom.xml`:
- Maven;
- `maven.compiler.release=25`;
- Paper API `26.2.build.135-stable`;
- Paper dependency scope `provided`.

Из `plugin.yml`:
- `api-version: '26.2'`;
- plugin main class `dev.raskol.classes.RaskolClasses`.

Из README и публичных API исходников:
- RaskolClasses документирует ItemsApi, CombatProfileRegistry, CombatProfile и EntityLevelProvider как интеграционный API для RaskolMobs.
- Combat profile registry и level provider getters существуют в главном классе.
- API marker version = 1.
- Полный публичный combat execution contract для всех требований RaskolMobs не подтверждён.

Также обнаружен Paper 26.2 research doc в RaskolClasses о TextDisplay; это подтверждает, что визуальные возможности Paper 26.2 уже исследовались в соседнем проекте, но конкретные API всё равно должны быть проверены для использования RaskolMobs.

## 3. RaskolNPC — ограниченная проверка

Репозиторий: `cryandprixlop/RaskolNPC`.

Проверены только README, docs/ARCHITECTURE.md и plugin.yml — исключительно для понимания публично заявленных границ интеграции. Не проводился аудит исходного кода.

Документы характеризуют проект как раннюю архитектурную разработку; README не заявляет готовый публичный RaskolMobs API. Указана целевая платформа Paper 26.2 / Java 25. Plugin descriptor использует api-version 26.2 и softdepend Towny.

**Запрет на изменение RaskolNPC полностью соблюдён.** Не создавались ветки, коммиты, PR и изменения файлов.

## 4. Что не проверено

- Наличие и доступность PostgreSQL/Redis на целевом сервере, версии, endpoint/credentials и operational policy.
- Реальные версии WorldGuard, RaskolZones, ModelEngine, LibsDisguises, PlaceholderAPI, Vault.
- Точная интеграционная последовательность RaskolClasses plugin lifecycle и способ API discovery на сервере.
- Полный combat contract, которого пока нет в проверенном публичном API.
- Полная исходная копия ТЗ 1.0: в текущем доступном контексте сохранено описание структуры/требований, но исходный 362-строчный файл не был доступен как отдельный репозиторный файл. Редакция 1.1 сохраняет известные требования и отмечает места для сверки с оригиналом.

## 5. Вывод S0

Можно переходить к фиксации документационной базы, но нельзя начинать реализацию combat integration до согласования API RaskolClasses. Нельзя заявлять готовую интеграцию RaskolNPC. Build baseline для RaskolMobs ещё не существует; Java 25 и Paper 26.2 зафиксированы как требования, конкретные Maven dependency/plugin descriptor будут добавлены отдельным проверяемым build step.

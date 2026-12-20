## Что изменено

В файле `.github/workflows/ci-cd.yml` исправлены четыре ошибки:

| # | Строка | Было | Стало |
|---|--------|------|-------|
| 1 | 24 | `cache-dependency-path: package-locks.json` | `package-lock.json` |
| 2 | 30 | `npm run lint:ci` | `npm run lint` |
| 4 | 40 | `node dist/main.js` | `node dist/index.js` |
| 5 | 71 | `bash scripts/deploy.sh artifacts deploy/staging` | `bash scripts/deploy.sh artifact deploy/staging` |

Первопричины из логов:

1. `Some specified paths were not resolved, unable to cache dependencies` — опечатка в имени lock-файла, `setup-node` не находил `package-locks.json` и прерывал пайплайн.
2. `npm error Missing script: "lint:ci"` — обращение к несуществующему скрипту; в `package.json` он называется `lint`.
3. `Error: Cannot find module '.../dist/main.js'` — smoke-чек указывал на несуществующий файл, сборка создаёт `dist/index.js`.
4. `Artifact directory not found: artifacts` (exit code 1) — артефакт скачивался в папку `artifact`, а `deploy.sh` вызывался с аргументом `artifacts`.

Отдельное замечание: `working-directory: test` в блоке «Run tests» **не был исправлен** — по живому логу тесты проходят (3 pass / 0 fail): npm находит `package.json` по восходящему поиску, а `node --test` корректно находит тесты в текущей директории. Статический анализ этого шага дал ложное срабатывание.

## Как проверено

- Каждое исправление — отдельный коммит в отдельной ветке (`fix/ci`, `fix/deploy`), отдельный pull request, отдельный запуск workflow. Цикл «лог → гипотеза → правка → перезапуск» проходил по одному багу за раз.
- Локально: `npm ci && npm run verify` — `Lint passed`, 3/3 теста, `Build completed` (Node 20.20.2, та же версия, что в CI).
- Итог CI: последний запуск в PR — Success (все job). Итог CD: после мержа в main деплой в staging — **Deployed**.

## Какие ограничения остались

- Деплой только в staging, нет job для production (потребовался бы отдельный job с approval).
- Кэширование в `setup-node` формально не даёт выигрыша: у проекта ноль внешних зависимостей, `package-lock.json` пустой.
- У job `deploy` нет механизма отката — при падении на позднем этапе предыдущая версия не восстанавливается.
- Хранение артефактов — стандартные 90 дней GitHub, без стратегии версионирования.

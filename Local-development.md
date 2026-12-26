# Локальная разработка

Как запустить и проверить LifeBase на своём компьютере (Windows, PowerShell). Все команды выполняются из корня репозитория.

## Один раз после клонирования

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend\requirements-dev.txt
.\.venv\Scripts\python.exe -m pre_commit install
npm ci --prefix web
Copy-Item .env.example .env
```

- `.venv` — виртуальное окружение: отдельная папка с Python и библиотеками проекта, чтобы они не смешивались с другими проектами.
- `pre_commit install` включает автоматические проверки перед коммитом и пушем.
- В `.env` впишите свои значения (секретный ключ, клиент Google). Файл не попадает в Git. Для локального входа используется отдельный проект Google, который остаётся в режиме Testing; в клиенте этого проекта указаны адреса `http://localhost:5173/api/v1/auth/google/callback` и `https://localhost/api/v1/auth/google/callback`, а в рабочем клиенте сайта localhost нет.
- Для поиска фильмов добавьте в `.env` строку `TMDB_API_TOKEN=...`: это **API Read Access Token** (длинная строка, начинается с `eyJ`) со страницы themoviedb.org → Settings → API. Не путайте с коротким API Key: тот передаётся в адресе запроса и может попасть в логи. Без токена всё работает, кроме поиска.

> Если папку проекта перенесли, `.venv` нужно пересоздать: внутри него зашиты старые пути. Удалите папку `.venv` и повторите первые две команды, затем `pre_commit install`.

## База данных

```powershell
.\.venv\Scripts\python.exe -m alembic -c backend\alembic.ini upgrade head
```
Создаёт или обновляет локальную базу `data/lifebase.db` до последней версии структуры.

## Запуск

Два окна PowerShell:

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --app-dir backend --reload
```
```powershell
npm --prefix web run dev
```

Откройте http://localhost:5173. Сайт пересылает запросы `/api` бэкенду на порту 8000. Описание API с кнопками для пробных запросов: http://localhost:8000/docs.

## Макеты сайта

После установки зависимостей сайта запустите в PowerShell из корня репозитория

```powershell
npm --prefix web run mockups
```

Откройте http://127.0.0.1:5175/ и выберите нужный экран. Сервер работает только на вашем компьютере. Для просмотра макетов вход и запуск бэкенда не нужны. Остановить сервер можно сочетанием Ctrl+C.

После изменения макетов выполните в PowerShell из корня репозитория

```powershell
npm --prefix web run mockups:check
```

Проверка сама запускает временный сервер и открывает макеты в Microsoft Edge на Windows. Она проверяет ссылки, шрифты и состояния экранов на двух ширинах, в обеих темах и на обоих языках. В конце появится число проверенных страниц или список ошибок. Внешний вид и удобство переходов оцените отдельно.

Подробности собраны в [инструкции к макетам](https://github.com/Pcinnabon/LifeBase/blob/main/design/mockups/README.md).

## Проверки

| Что | Команда |
|---|---|
| Все проверки, как перед коммитом | `.\.venv\Scripts\python.exe -m pre_commit run --all-files` |
| Тесты бэкенда | `.\.venv\Scripts\python.exe -m pytest backend` |
| Тесты бэкенда с покрытием (как в CI) | `.\.venv\Scripts\python.exe -m pytest backend --cov --cov-config=backend/pyproject.toml` |
| Тесты сайта | `npm --prefix web test` |
| Тесты сайта с покрытием | `npm --prefix web run coverage` |
| Сайт в браузере WebKit, как на iPhone (один раз перед первым запуском: `npx --prefix web playwright install webkit`) | `npm --prefix web run e2e` |
| Сборка сайта | `npm --prefix web run build` |
| Бюджет размера сборки (после сборки) | `npm --prefix web run size` |
| Дизайн-токены в CSS и Kotlin (после правки `design/tokens.json`) | `npm --prefix web run tokens:generate` |
| Обновить иконки после изменения `design/logo.svg` | `npm --prefix web run icons:generate` |
| Проверить совпадение иконок с исходником | `npm --prefix web run icons:check` |
| Витрина дизайн-системы (откройте http://localhost:5174) | `npm --prefix web run showcase` |
| Скриншоты витрины, как в CI (нужен запущенный Docker Desktop) | `npm --prefix web run showcase:docker` |
| Новые эталонные скриншоты после задуманного изменения дизайна | `npm --prefix web run showcase:update` |

### Витрина и её скриншоты

Витрина дизайн-системы — отдельный маленький сайт из настоящих компонентов LifeBase с выдуманными данными: цвета, шрифты, движение, кнопки, поля, диалоги. Язык, тема, ширина телефона и режим «Рядом» (телефон и компьютер рядом в выбранной теме) переключаются вверху.

Скриншотные тесты фотографируют каждую страницу витрины в WebKit (iPhone) и Chromium (Android и компьютер) и сравнивают с эталонами в `web/e2e-showcase/__screenshots__/`. Шрифты в Windows и Linux рисуются чуть по-разному, поэтому снимки делаются только в Linux — внутри Docker, в официальном образе Playwright; CI работает в том же образе.

Если вы изменили компонент специально и проверка «Design showcase screenshots» упала:

1. Запустите Docker Desktop.
2. В PowerShell в папке репозитория выполните `npm --prefix web run showcase:update`. Первый раз скачивается образ (около 2 ГБ), потом несколько минут ставятся зависимости и снимаются страницы.
3. Посмотрите изменившиеся картинки в `web/e2e-showcase/__screenshots__/` и закоммитьте их вместе с изменением.

Если упало без задуманного изменения — это и есть найденная ошибка: в CI у проверки есть отчёт `showcase-report` с картинками «было / стало / разница».

## Тестовый вход без Google

Для проверок на локальном сайте используется выдуманный тестовый пользователь, а не ваш настоящий аккаунт (настоящий — только для проверок на сервере). Скрипт создаёт его в локальной базе при первом запуске (по умолчанию `tester@example.test`) и выдаёт сессию:

```powershell
.\.venv\Scripts\python.exe scripts\dev_sign_in.py
```

Он печатает строку `document.cookie = ...`. Откройте локальный сайт (если вошли под другим аккаунтом, сначала выйдите), нажмите F12, вкладка Console, вставьте строку и нажмите Enter: страница перезагрузится уже под тестовым пользователем. Параметры: `--email` и `--name` для другого тестового пользователя, `--new-user-onboarding`, чтобы новый пользователь начал с первичной настройки. На сервере скрипт не работает.

## Пользователь для локального входа через Google

По умолчанию регистрация закрыта (режим `allowlist`). Разрешите свой email:

```powershell
.\.venv\Scripts\python.exe scripts\manage_users.py allow <ваш email>
```

## Демо-данные

Чтобы не заполнять списки руками, загрузите выдуманные данные из `seed/`: три демо-человека, два списка фильмов, метки и оценки. Демо-люди войти не могут (у них нет Google), поэтому сначала один раз войдите сами, а потом добавьте свой аккаунт во все демо-списки:

```powershell
.\.venv\Scripts\python.exe scripts\load_demo.py --member <ваш email>
```

Выдуманные месяцы трат для раздела «Траты» загружает отдельный скрипт, аккаунт должен уже существовать:

```powershell
.\.venv\Scripts\python.exe scripts\load_demo_expenses.py <ваш email>
```

Выдуманный дом для раздела «Дом и кухня» (остатки, рецепты, меню на неделю):

```powershell
.\.venv\Scripts\python.exe scripts\load_demo_storage.py <ваш email>
```

Повторно загрузить нельзя (скрипт откажется), на сервере скрипт не работает. Чтобы начать с чистой базы, удалите файл `data\lifebase.db` и снова примените миграции.

## Данные TMDB

Условия TMDB запрещают хранить их данные дольше 6 месяцев, поэтому названия, годы и постеры записей периодически запрашиваются заново. На сервере это делает ежедневный таймер. Локально, например чтобы демо-записи получили названия на двух языках, команду можно запустить вручную (нужен `TMDB_API_TOKEN` в `.env`):

```powershell
.\.venv\Scripts\python.exe scripts\refresh_tmdb.py
```

Команда обновляет записи, которые давно не обновлялись или ещё ни разу не получали данные TMDB, и пишет, сколько записей изменилось.

## Репетиция сервера в Docker

Нужен запущенный Docker Desktop и файл `.env.docker` (не в Git) с `APP_ENV=production`, `PUBLIC_URL=https://localhost`, `CADDY_HSTS_MAX_AGE=0` и `COMPOSE_FILE=docker-compose.yml;deploy/compose.https.yml`.

```powershell
docker compose --env-file .env.docker up --build -d
docker compose --env-file .env.docker logs -f
docker compose --env-file .env.docker down
```
Сайт откроется на https://localhost. Это та же сборка, что пойдёт на сервер.

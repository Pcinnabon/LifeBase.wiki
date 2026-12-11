# Задачи и PR

Как в проекте ведутся задачи и как изменения попадают в `main`. Правила для Claude — в [CLAUDE.md](https://github.com/Pcinnabon/LifeBase/blob/main/CLAUDE.md), раздел «Task tracking».

## Где что лежит

| Что | Где |
|---|---|
| План по этапам | [CLAUDE.md](https://github.com/Pcinnabon/LifeBase/blob/main/CLAUDE.md), раздел «Roadmap» |
| Задачи, баги, беклог | [Issues](https://github.com/Pcinnabon/LifeBase/issues) |
| Доска | [Projects → LifeBase](https://github.com/orgs/Pcinnabon/projects/1) |
| Этапы с прогрессом | [Milestones](https://github.com/Pcinnabon/LifeBase/milestones) |
| Техническая документация | [docs/](https://github.com/Pcinnabon/LifeBase/tree/main/docs) (на английском) |
| Объяснения и инструкции | Эта Wiki (на русском) |
| Личные продуктовые заметки | `private/product-notes.md` на компьютере автора, не в Git |

## Метки

| Метка | Значение |
|---|---|
| `roadmap` | Шаг плана |
| `backlog` | Отложенная идея с условием, когда к ней вернуться |
| `bug` | Ошибка |
| `enhancement` | Улучшение |
| `tech-debt` | Технический долг |
| `documentation` | Документация |
| `area: backend`, `area: web`, `area: ops` | Часть проекта: сервер, сайт, эксплуатация |
| `needs: author` | Ждёт решения или действия автора |

## Как изменение попадает в main

1. Когда Claude начинает работу, задача переезжает на доске в колонку In Progress и назначается на вас.
1. Под задачу создаётся ветка: `feat/...`, `fix/...`, `chore/...` или `docs/...`.
2. Перед коммитом автоматически проходят проверки (секреты, стиль, типы), перед пушем — тесты.
3. Открывается PR, в описании `Fixes #N` — номер задачи (если шаг делается в несколько PR, у промежуточных `Part of #N`, и задача закрывается последним).
4. GitHub Actions запускает 5 проверок. Пока хоть одна красная, слить нельзя.
5. Claude спрашивает «сливаем?», и только после вашего «да» сливает. Задача закрывается сама, карточка на доске переезжает в Done.

## Новая идея или баг

Просто скажите Claude — он заведёт задачу. Или сами: **Issues → New issue**. Пишите на английском: репозиторий публичный. Ничего личного в задачах.

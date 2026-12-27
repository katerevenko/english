# Курс английского

Уроки английского (~45 минут) для русскоязычной ученицы по учебникам Cambridge University Press:

1. Raymond Murphy, *Essential Grammar in Use* (A1–A2).
2. Raymond Murphy, *English Grammar in Use* (B1–B2).
3. Martin Hewings, *Advanced Grammar in Use* (C1–C2).
4. Серия *English Vocabulary in Use* (Elementary — Advanced).

Уроки — простые HTML-страницы, удобные для телефона: теория прямо на странице, задания с полями ввода, ответы и время на странице сохраняются в браузере, в конце кнопка «Скопировать ответы». Курс начинается с теста уровня (урок 00), по нему составляется план.

**Сайт:** https://katerevenko.github.io/english/

- `plan.md` — план курса (до теста уровня — черновой каркас по уровням).
- `lessons/NN/` — уроки; `lessons/00/` — тест уровня.
- `tests/NN/` — еженедельные контрольные.
- `answers/`, `notes/` — присланные ответы и их разбор.
- `errors/NN/` — страницы разбора ошибок по урокам (генерирует `tools/build_errors.py`).
- `topics/` — карта тем A1–C2 с прогрессом (https://katerevenko.github.io/english/topics/), данные в `topics/topics.json`.
- `tools/lesson_template.html` — шаблон страницы обычного урока.
- `AGENTS.md` — правила подготовки уроков и процесс.

## Учебники

PDF не хранятся в репозитории и не скачиваются (`books/` и `*.pdf` в `.gitignore`): уроки самодостаточны, в шапке урока — ссылка на книгу и номер Unit.

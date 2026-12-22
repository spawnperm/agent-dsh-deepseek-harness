---
name: dsh-headless-coding
description: Запуск кодинг-задач через DeepSeek Harness в headless режиме. Использовать когда нужна автоматизация написания/анализа/рефакторинга Python кода без интерактивного TUI.
---

# Навык: DSH Headless Coding Automation

## Когда использовать
Пользователь просит автоматизировать кодинг-задачу через dsh (headless batch mode), интеграцию в CI/CD пайплайн или shell script.

## Команды запуска
```bash
# Одна задача → ответ в stdout
dsh headless "напиши функцию сортировки слиянием на Python с тестами"

# С указанием рабочей директории
cd /path/to/project && dsh headless "проанализируй src/main.py на уязвимости"

# Интерактивный режим (требует ANSI terminal)
dsh tui --profile headless
```

## Конфигурация RouterAI
Файл `config/dsh-cordis-patch.yml` содержит провайдер RouterAI с моделями deepseek-v4-flash по умолчанию. Ключ через env `ROUTERAI_API_KEY`.

## Типичные задачи
| Задача | Пример команды |
|--------|---------------|
| Код-генерация | `dsh headless "создай REST API на FastAPI"` |
| Code review | `dsh headless "найди баги в tests/"` |
| Рефакторинг | `dsh headless "вынеси дублированный код в utils.py"` |
| Debugging | `dsh headless "почему падают тесты test_x?"` |

## Интеграция с экосистемой
- Читает `~/UnslothWiki/solutions/` перед сложными задачами (через knowledge-base skill)
- Health-check: `wiki-health --agent dsh` проверяет готовность
- Каталог агентов: metaverse/docs/agents-catalog.md строка "DeepSeek Harness (dsh)"

## Ограничения
- Stateless by design: каждый вызов независим, нет session persistence между runs
- MCP серверы требуют отдельной настройки profile bundles (см. wiki/solutions/004)
- TUI не работает в чистом pipe/headless окружении

# MCP Router · AI Hub

[**Отметить прогресс в GitHub Issues**](https://github.com/Lepridude/mcp-router/issues/1) · [Архитектура и компоненты](docs/architecture.md)

Первый прототип для локального делегирования задач. MCP-клиент запускает `router.py` через stdio. Инструмент `ask_local` передаёт один текстовый запрос локальной Ollama и возвращает ответ. Файлы и команды модель не исполняет.

| Профиль | Модель | Назначение |
| --- | --- | --- |
| fast (по умолчанию) | qwen2.5:1.5b | Проверка связи, короткие вопросы |
| coding | qwen2.5-coder:7b | Код, если хватает памяти |

## Первый запуск на macOS или Fedora

Понадобятся Git, Python 3.11+ с venv и [Ollama](https://ollama.com/download). Запусти приложение Ollama или запусти `ollama serve` в отдельном терминале, если сервис ещё не работает. Для загрузки пакетов и весов нужен интернет.

```bash
git clone https://github.com/Lepridude/mcp-router.git
cd mcp-router
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest -v
ollama pull qwen2.5:1.5b
.venv/bin/python -c 'from router import ask_local; print(ask_local("Сколько будет 7 плюс 5?"))'
```

Четыре теста используют имитацию ответа Ollama. Последняя команда требует реальной модели. Для проверки локальной работы повтори её без интернета. Профиль coding требует отдельной загрузки `ollama pull qwen2.5-coder:7b`.

## Подключить к Codex CLI

Выполни из корня клонированного проекта при установленном [Codex CLI](https://developers.openai.com/codex/cli/).

```bash
codex mcp add mcp-router -- "$PWD/.venv/bin/python" "$PWD/router.py"
codex mcp list
```

В новой сессии Codex попроси «Вызови ask_local с профилем fast и вопросом о сумме 7 и 5. Покажи ответ». Проверь событие вызова инструмента. Удалить регистрацию можно командой `codex mcp remove mcp-router`.

## Данные и расходы

Сервер обращается только к 127.0.0.1:11434, игнорирует системный HTTP-прокси и запрещает перенаправления. Запасного облачного провайдера нет. Используй локально загруженные веса и доверенную установку Ollama. Сам Codex работает по условиям своего тарифа и может получать текст и результаты инструмента. Для полностью автономной проверки используй прямой вызов Python. Не передавай секреты. Ответ модели проверяй перед применением.

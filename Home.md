# codex-review

Скилл для [Claude Code](https://docs.anthropic.com/en/docs/claude-code): независимый code review через [OpenAI Codex CLI](https://github.com/openai/codex).

**Принцип:** один AI пишет код, другой проверяет. Cross-model review ловит баги, которые один model пропускает.

## Навигация

| Страница | Описание |
|----------|----------|
| [Architecture](Architecture) | Data flow, компоненты, scope detection |
| [Usage](Usage) | Команды, аргументы, примеры вывода |
| [Security](Security) | Sandbox, 4 слоя защиты, integrity check |
| [Changelog](Changelog) | История изменений |

## Как это работает

```mermaid
flowchart LR
    A["👨‍💻 Claude Code\n(пишет код)"] -->|"/codex-review"| B["🔍 Codex CLI\n(read-only sandbox)"]
    B --> C{Verdict}
    C -->|APPROVED| D["✅ Деплой"]
    C -->|NEEDS_CHANGES| E["🔧 Claude\nисправляет findings"]
    E --> A
```

## Требования

| Компонент | Установка |
|-----------|-----------|
| Claude Code | [docs.anthropic.com](https://docs.anthropic.com/en/docs/claude-code) |
| Codex CLI ≥0.116 | `npm install -g @openai/codex` |
| OPENAI_API_KEY | env variable |
| Git repo | любой проект |

## Установка

```bash
mkdir -p ~/.claude/skills/codex-review
curl -o ~/.claude/skills/codex-review/SKILL.md \
  https://raw.githubusercontent.com/TimmyZinin/codex-review/main/SKILL.md
```

## Быстрый старт

```bash
# Ревью текущих изменений
/codex-review

# Фокус на безопасности
/codex-review security

# Конкретный файл
/codex-review src/api/users.py
```

## Экосистема ревью

```mermaid
flowchart TD
    CODE["Код готов"] --> QUICK["🚀 /mm-review\nMiniMax M2.5 · ~30 сек\nАрхитектура, нейминг"]
    CODE --> DEEP["🔬 /codex-review\nOpenAI Codex · ~2-5 мин\nSecurity, финальный гейт"]
    CODE --> FULL["🛡️ /combo-review\nMiniMax → Codex · ~5-7 мин\nПолный аудит перед деплоем"]

    QUICK --> FIX["Фикс findings"]
    DEEP --> FIX
    FULL --> FIX
    FIX --> DEPLOY["🚀 Деплой"]
```

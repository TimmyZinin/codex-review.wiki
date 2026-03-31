# codex-review — Wiki

Скилл для Claude Code: независимый code review через OpenAI Codex CLI.

## Навигация

- [[Architecture]] — как работает скилл, data flow
- [[Usage]] — примеры использования, аргументы
- [[Security]] — модель безопасности, sandbox, ограничения
- [[Changelog]] — лог изменений

## Обзор

`codex-review` — это скилл для Claude Code, который запускает OpenAI Codex CLI как независимого ревьюера кода. Cross-model review: один AI пишет, другой проверяет.

```mermaid
flowchart LR
    A[Claude Code<br/>writer] -->|/codex-review| B[Codex CLI<br/>read-only sandbox]
    B --> C{Verdict}
    C -->|APPROVED| D[✅ Готово]
    C -->|NEEDS_CHANGES| E[Claude<br/>исправляет findings]
    E --> A
```

## Требования

| Компонент | Версия | Установка |
|-----------|--------|-----------|
| Claude Code | latest | [docs.anthropic.com](https://docs.anthropic.com/en/docs/claude-code) |
| Codex CLI | ≥0.116 | `npm install -g @openai/codex` |
| OPENAI_API_KEY | — | env variable |
| Git | любая | в системе |

## Экосистема ревью

```mermaid
flowchart TD
    subgraph "Review Skills"
        CR["/codex-review<br/>OpenAI Codex<br/>~2-5 мин"]
        MR["/mm-review<br/>MiniMax M2.5<br/>~30 сек"]
        COMBO["/combo-review<br/>MiniMax → Codex<br/>~5-7 мин"]
    end

    CODE[Код готов] --> MR
    CODE --> CR
    CODE --> COMBO
    
    MR -->|быстрая проверка| FIX[Фикс findings]
    CR -->|финальный гейт| FIX
    COMBO -->|полный аудит| FIX
    FIX --> DEPLOY[Деплой]
```

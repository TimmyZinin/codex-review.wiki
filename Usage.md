# Usage

## Команды

| Команда | Что делает |
|---------|-----------|
| `/codex-review` | Ревью текущих staged/unstaged изменений |
| `/codex-review security` | Фокус на безопасности (OWASP Top 10) |
| `/codex-review path/to/file.py` | Ревью конкретного файла |
| `/codex-review "любой текст"` | Кастомный фокус ревью |
| `/codex-review --yolo` | Без sandbox (⚠️ только по явному запросу) |

## Workflow

```mermaid
stateDiagram-v2
    [*] --> Writing: Claude пишет код
    Writing --> Staged: git add
    Staged --> Reviewing: /codex-review
    Reviewing --> Approved: APPROVED
    Reviewing --> NeedsChanges: NEEDS_CHANGES
    NeedsChanges --> Fixing: Claude исправляет findings
    Fixing --> Staged: git add (fix)
    Approved --> Deploy: Готово к деплою
    Deploy --> [*]
```

## Определение scope

```mermaid
flowchart TD
    R["/codex-review"] --> CHECK{Что есть в git?}
    CHECK -->|staged| A["Ревью staged\n(git diff --cached)"]
    CHECK -->|unstaged| B["Ревью unstaged\n(git diff)"]
    CHECK -->|оба| C["Ревью staged + unstaged"]
    CHECK -->|ничего| D["Показать git log -5\nСпросить range"]
```

## Формат вывода

Findings сортируются по severity. CRITICAL и HIGH показываются полностью, MEDIUM и LOW — кратко.

```mermaid
flowchart LR
    V["VERDICT"] --> A["✅ APPROVED\nНет проблем"]
    V --> N["⚠️ NEEDS_CHANGES\nN critical, M high"]

    N --> F["FINDINGS"]
    F --> C["🔴 CRITICAL\nполный вывод"]
    F --> H["🟠 HIGH\nполный вывод"]
    F --> M["🟡 MEDIUM\nтолько заголовок + file"]
    F --> L["🟢 LOW\nтолько заголовок + file"]
```

### Пример: NEEDS_CHANGES

```
CODEX REVIEW

VERDICT: NEEDS_CHANGES (1 critical, 1 high)

FINDINGS:

[CRITICAL] SQL injection in user search
File: src/api/users.py:42
Issue: String concatenation in SQL query allows injection
Fix: Use parameterized query with %s placeholders

[HIGH] Missing rate limiting on login endpoint
File: src/api/auth.py:28
Issue: No rate limiter — brute-force attack possible
Fix: Add rate limiting middleware (e.g. slowapi)

[MEDIUM] Unused import — src/utils.py:3
[LOW] Variable naming — src/api/users.py:15
```

### Пример: APPROVED

```
CODEX REVIEW

VERDICT: APPROVED

No issues found.
```

## Критерии ревью

```mermaid
mindmap
  root((Review Criteria))
    Correctness
      Logic errors
      Off-by-one
      Null/undefined
      Race conditions
      Unhandled edge cases
    Security
      SQL injection
      XSS
      Command injection
      Hardcoded secrets
      Broken auth/authz
      SSRF
      Path traversal
    Architecture
      Coupling
      Separation of concerns
      Naming
      Duplication
    Tests
      Missing coverage
      Uncovered edge cases
```

## Что Codex НЕ делает

- ❌ Не хвалит код
- ❌ Не выдумывает метрики (coverage %, complexity scores)
- ❌ Не гадает о намерениях разработчика
- ❌ Не создаёт файлы
- ❌ Не заполняет пустоту filler'ом — если проблем нет, скажет "No issues found"

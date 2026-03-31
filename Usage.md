# Usage

## Базовое использование

### Ревью текущих изменений

```
/codex-review
```

Автоматически определяет scope:
- Есть staged (git add) → ревью staged
- Есть unstaged → ревью unstaged
- Оба → ревью обоих
- Ничего нет → покажет последние коммиты и спросит

### Security-фокус

```
/codex-review security
```

Фокус на OWASP Top 10: инъекции, секреты, авторизация, SSRF, path traversal.

### Конкретный файл

```
/codex-review src/api/users.py
```

Полный анализ указанного файла в контексте репозитория.

### Кастомный фокус

```
/codex-review "проверь обработку ошибок и edge cases"
```

### Без sandbox (опасно)

```
/codex-review --yolo
```

⚠️ Только по явному запросу. Снимает все ограничения sandbox.

## Формат вывода

```mermaid
flowchart TD
    V[VERDICT] --> A[APPROVED]
    V --> N[NEEDS_CHANGES<br/>N critical, M high]
    
    N --> F[FINDINGS]
    F --> C["[CRITICAL] — полностью"]
    F --> H["[HIGH] — полностью"]
    F --> M["[MEDIUM] — кратко"]
    F --> L["[LOW] — кратко"]
```

### Пример вывода

```
CODEX REVIEW

VERDICT: NEEDS_CHANGES (1 critical, 1 high)

FINDINGS:

[CRITICAL] SQL injection in user search
File: src/api/users.py:42
Issue: String concatenation in SQL query
Fix: Use parameterized query

[HIGH] Missing rate limiting on login endpoint  
File: src/api/auth.py:28
Issue: No rate limiter, brute-force possible
Fix: Add rate limiting middleware

[MEDIUM] Unused import
File: src/utils.py:3

[LOW] Variable naming
File: src/api/users.py:15
```

## Workflow

```mermaid
stateDiagram-v2
    [*] --> Writing: Claude пишет код
    Writing --> Committed: git commit
    Committed --> Reviewing: /codex-review
    Reviewing --> Approved: VERDICT: APPROVED
    Reviewing --> NeedsChanges: VERDICT: NEEDS_CHANGES
    NeedsChanges --> Fixing: Claude исправляет
    Fixing --> Committed: git commit (fix)
    Approved --> [*]: Готово к деплою
```

## Критерии ревью

| Категория | Что проверяет |
|-----------|--------------|
| **Correctness** | Логические ошибки, off-by-one, null/undefined, race conditions, unhandled edge cases |
| **Security** | Injection (SQL, XSS, command), hardcoded secrets, broken auth/authz, SSRF, path traversal |
| **Architecture** | Coupling, separation of concerns, naming, duplication |
| **Tests** | Отсутствие тестов на новый код, непокрытые edge cases |

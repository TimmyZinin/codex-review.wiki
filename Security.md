# Security

## Модель безопасности

```mermaid
flowchart TD
    subgraph "Защитные слои"
        L1[Layer 1: Sandbox<br/>codex -s read-only]
        L2[Layer 2: Prompt Constraints<br/>жёсткий список разрешённых команд]
        L3[Layer 3: Pre/Post Check<br/>сравнение git status]
        L4[Layer 4: User Control<br/>авто-откат запрещён]
    end

    L1 --> L2 --> L3 --> L4
```

## Sandbox режимы

| Режим | Флаг | Что может Codex |
|-------|------|-----------------|
| **read-only** (дефолт) | `-s read-only` | Только чтение файлов |
| **workspace-write** | `-s workspace-write` | Запись в рабочую директорию |
| **yolo** | `--dangerously-bypass-approvals-and-sandbox` | Всё (⚠️ опасно) |

## Hard Constraints в промпте

Codex получает явный список запретов:

```
Do NOT modify, create, or delete any files
Do NOT run git checkout, git reset, git commit, git rebase, git stash, git push
Do NOT run formatters, linters with --fix, or any auto-fix tools
Do NOT install or remove dependencies
Do NOT apply patches or write to any file
Do NOT spawn sub-agents
```

### Разрешённые команды

```
git diff, git log, git show, cat, head, tail, grep, find, tree, wc, file
```

## Проверка целостности

```mermaid
sequenceDiagram
    participant S as Скилл
    participant G as Git Repo

    Note over S: ДО запуска Codex
    S->>G: git status --porcelain
    S->>S: Сохранить в /tmp/pre-{ts}.txt

    Note over S: Codex работает...

    Note over S: ПОСЛЕ завершения Codex
    S->>G: git status --porcelain
    S->>S: Сохранить в /tmp/post-{ts}.txt
    
    S->>S: diff pre vs post
    
    alt Файлы изменились
        S->>S: ⚠️ WARNING<br/>Показать изменения<br/>НЕ откатывать
    else Всё чисто
        S->>S: ✅ Integrity OK
    end
```

## Принцип минимальных привилегий

- Codex **не знает** пароли, токены, API ключи — только код в репозитории
- Sandbox ограничивает syscalls на уровне ОС
- Даже если промпт-инъекция обойдёт текстовые constraints, sandbox не даст записать файлы
- Пользователь **всегда** принимает финальное решение (авто-откат запрещён)

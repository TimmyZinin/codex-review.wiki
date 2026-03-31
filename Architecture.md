# Architecture

## Data Flow

Полный цикл от запуска команды до результата.

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant CC as Claude Code
    participant S as SKILL.md
    participant CX as Codex CLI
    participant G as Git Repo

    U->>CC: /codex-review
    CC->>S: Загрузка протокола
    CC->>G: git diff --cached / git diff
    CC->>G: git status --porcelain (snapshot)
    
    Note over CC: Сборка промпта<br/>с hard constraints
    
    CC->>CX: codex exec -s read-only < prompt.md
    
    Note over CX: Read-only sandbox:<br/>только git diff, cat, grep
    
    CX->>G: git diff, git log, cat (read-only)
    CX->>CC: Structured review output
    
    CC->>G: git status --porcelain (post-check)
    
    alt Файлы изменились
        CC->>U: ⚠️ WARNING + git status
    end
    
    CC->>U: VERDICT + FINDINGS
    
    alt NEEDS_CHANGES
        U->>CC: Исправить
        CC->>G: Применить фиксы
    end
```

## Компоненты

```mermaid
flowchart TD
    subgraph "Скилл codex-review"
        PREREQ[1. Prerequisites<br/>codex installed?<br/>git repo?]
        SCOPE[2. Scope Detection<br/>staged / unstaged / file / range]
        SNAP_PRE[3. Pre-snapshot<br/>git status → /tmp/]
        PROMPT[4. Prompt Assembly<br/>hard constraints + criteria]
        EXEC[5. Codex Execution<br/>codex exec -s read-only]
        SNAP_POST[6. Post-check<br/>diff pre vs post status]
        OUTPUT[7. Results<br/>VERDICT + FINDINGS]
        ACTION[8. Actions<br/>fix / approve]
    end

    PREREQ --> SCOPE --> SNAP_PRE --> PROMPT --> EXEC --> SNAP_POST --> OUTPUT --> ACTION
```

## Scope Detection

```mermaid
flowchart TD
    START[/codex-review args/] --> HAS_ARG{Есть аргумент?}
    
    HAS_ARG -->|файл| FILE_CHECK{test -f path?}
    FILE_CHECK -->|да| FILE_SCOPE[Scope: файл]
    FILE_CHECK -->|нет| ERROR[Ошибка: файл не найден]
    
    HAS_ARG -->|security / текст| CUSTOM[Custom focus + diff scope]
    HAS_ARG -->|--yolo| YOLO[Bypass sandbox]
    
    HAS_ARG -->|нет| STAGED{git diff --cached?}
    STAGED -->|да| S_SCOPE[Scope: staged]
    STAGED -->|нет| UNSTAGED{git diff?}
    UNSTAGED -->|да| U_SCOPE[Scope: unstaged]
    UNSTAGED -->|нет| ASK[Показать git log,<br/>спросить range]
```

## Файловая структура

```
~/.claude/skills/codex-review/
└── SKILL.md          # Определение скилла (протокол, промпт, аргументы)

/tmp/                 # Временные файлы (одна сессия)
├── codex-review-pre-{ts}.txt      # git status до
├── codex-review-post-{ts}.txt     # git status после
├── codex-review-prompt-{ts}.md    # Промпт для Codex
├── codex-review-output-{ts}.txt   # Вывод Codex
└── codex-review-stderr-{ts}.txt   # Ошибки Codex
```

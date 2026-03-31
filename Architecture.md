# Architecture

## Полный цикл ревью

```mermaid
sequenceDiagram
    participant U as 👨‍💻 Пользователь
    participant CC as Claude Code
    participant SK as SKILL.md
    participant CX as Codex CLI
    participant G as Git Repo

    U->>CC: /codex-review
    CC->>SK: Загрузка протокола
    
    rect rgb(240, 248, 255)
        Note over CC,G: Определение scope
        CC->>G: git diff --cached
        CC->>G: git diff
    end

    CC->>G: git status --porcelain → pre-snapshot

    rect rgb(255, 248, 240)
        Note over CC,CX: Сборка и запуск
        CC->>CC: Собрать промпт с hard constraints
        CC->>CX: codex exec -s read-only < prompt.md
        CX->>G: git diff, cat, grep (read-only)
        CX->>CC: Structured review output
    end

    CC->>G: git status --porcelain → post-snapshot
    CC->>CC: diff(pre, post)

    alt Файлы изменились
        CC->>U: ⚠️ WARNING + список изменений
    end

    CC->>U: VERDICT + FINDINGS

    alt NEEDS_CHANGES
        U->>CC: Исправить
        CC->>G: Фиксы по findings
    end
```

## 8 этапов протокола

```mermaid
flowchart TD
    S1["1️⃣ Prerequisites\ncodex installed?\ngit repo?"]
    S2["2️⃣ Scope Detection\nstaged / unstaged /\nfile / commit range"]
    S3["3️⃣ Pre-snapshot\ngit status → /tmp/pre-ts.txt"]
    S4["4️⃣ Prompt Assembly\nhard constraints +\nreview criteria +\ncustom focus"]
    S5["5️⃣ Codex Execution\ncodex exec -s read-only\ntimeout: 10 мин"]
    S6["6️⃣ Integrity Check\ndiff pre vs post\ngit status"]
    S7["7️⃣ Results\nVERDICT +\nFINDINGS by severity"]
    S8["8️⃣ Actions\nfix findings /\napprove"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8

    style S1 fill:#e8f5e9
    style S2 fill:#e8f5e9
    style S3 fill:#fff3e0
    style S4 fill:#fff3e0
    style S5 fill:#e3f2fd
    style S6 fill:#fce4ec
    style S7 fill:#f3e5f5
    style S8 fill:#f3e5f5
```

## Scope Detection — логика определения что ревьюить

```mermaid
flowchart TD
    START["/codex-review args"] --> HAS_ARG{Есть аргумент?}

    HAS_ARG -->|"путь к файлу"| FILE_CHECK{"test -f path?\ngit ls-files?"}
    FILE_CHECK -->|да| FILE_SCOPE["Scope: файл\nПолный анализ"]
    FILE_CHECK -->|нет| ERROR["❌ Файл не найден\nили не в git"]

    HAS_ARG -->|"security / текст"| CUSTOM["Custom focus +\nauto-detect diff scope"]
    HAS_ARG -->|"--yolo"| YOLO["⚠️ Bypass sandbox"]

    HAS_ARG -->|нет| STAGED{"git diff\n--cached?"}
    STAGED -->|есть| S_SCOPE["Scope: staged changes"]
    STAGED -->|пусто| UNSTAGED{"git diff?"}
    UNSTAGED -->|есть| U_SCOPE["Scope: unstaged changes"]
    UNSTAGED -->|пусто| HISTORY["Показать git log -5\nСпросить commit range"]

    style ERROR fill:#ffcdd2
    style YOLO fill:#fff9c4
```

## Prompt Architecture

```mermaid
flowchart LR
    subgraph "Промпт для Codex"
        HC["🔒 Hard Constraints\n- NO file modifications\n- NO git write ops\n- NO installs\n- NO sub-agents"]
        AC["✅ Allowed Commands\ngit diff, git log,\ncat, grep, find,\ntree, wc, file"]
        CR["📋 Review Criteria\nCorrectness\nSecurity\nArchitecture\nTests"]
        OF["📝 Output Format\nVERDICT\nFINDINGS by severity\nfile:line references"]
        CF["🎯 Custom Focus\nsecurity / file /\ncustom text"]
    end

    HC --> AC --> CR --> CF --> OF
```

## Файловая структура

```
~/.claude/skills/codex-review/
└── SKILL.md              # Определение скилла

/tmp/ (временные, одна сессия)
├── codex-review-pre-{ts}.txt       # git status до запуска
├── codex-review-post-{ts}.txt      # git status после
├── codex-review-prompt-{ts}.md     # Промпт для Codex
├── codex-review-output-{ts}.txt    # Вывод Codex (stdout)
└── codex-review-stderr-{ts}.txt    # Ошибки Codex (stderr)
```

# Security

## 4 слоя защиты

```mermaid
flowchart TD
    subgraph "Layer 1 — OS Sandbox"
        L1["codex -s read-only\nОграничение syscalls на уровне ОС\nCodex физически не может\nзаписать файлы"]
    end

    subgraph "Layer 2 — Prompt Constraints"
        L2["Hard constraints в промпте\nЯвный список запрещённых\nи разрешённых команд"]
    end

    subgraph "Layer 3 — Integrity Check"
        L3["Pre/post git status\nСравнение до и после\nМгновенное обнаружение\nлюбых изменений"]
    end

    subgraph "Layer 4 — User Control"
        L4["Авто-откат ЗАПРЕЩЁН\nПользователь принимает\nвсе решения"]
    end

    L1 --> L2 --> L3 --> L4

    style L1 fill:#e8f5e9
    style L2 fill:#e3f2fd
    style L3 fill:#fff3e0
    style L4 fill:#f3e5f5
```

## Sandbox режимы

| Режим | Флаг | Доступ | Когда использовать |
|-------|------|--------|-------------------|
| **read-only** | `-s read-only` | Только чтение | По умолчанию. Стандартный ревью |
| **workspace-write** | `-s workspace-write` | Чтение + запись в CWD | Когда нужен авто-фикс |
| **yolo** | `--dangerously-bypass-...` | Всё | ⚠️ Только по явному запросу |

```mermaid
flowchart LR
    DEFAULT["По умолчанию"] --> RO["🔒 read-only"]
    USER_FLAG["--yolo флаг"] --> YOLO["⚠️ bypass sandbox"]
    ENV["REVIEW_CODEX_FLAGS"] --> CUSTOM["Кастомный режим"]

    style RO fill:#e8f5e9
    style YOLO fill:#ffcdd2
    style CUSTOM fill:#fff3e0
```

## Hard Constraints

Codex получает в промпте **жёсткие ограничения**, нарушение любого = failed review:

### Запрещено

```
❌ Модифицировать, создавать или удалять файлы
❌ git checkout, git reset, git commit, git rebase, git stash, git push
❌ Запускать форматтеры, линтеры с --fix, авто-фикс инструменты
❌ Устанавливать или удалять зависимости
❌ Применять патчи
❌ Создавать суб-агентов
```

### Разрешено

```
✅ git diff    ✅ git log     ✅ git show
✅ cat         ✅ head        ✅ tail
✅ grep        ✅ find        ✅ tree
✅ wc          ✅ file
```

## Integrity Check — проверка целостности

```mermaid
sequenceDiagram
    participant S as Скилл
    participant G as Git Repo
    participant T as /tmp/

    Note over S,G: ДО запуска Codex
    S->>G: git status --porcelain
    S->>T: Сохранить pre-{timestamp}.txt

    rect rgb(255, 248, 240)
        Note over S: Codex работает (до 10 мин)
    end

    Note over S,G: ПОСЛЕ завершения Codex
    S->>G: git status --porcelain
    S->>T: Сохранить post-{timestamp}.txt

    S->>S: diff(pre, post)

    alt Различия найдены
        S-->>S: ⚠️ WARNING
        S->>G: git status --short
        S->>G: git diff --name-only
        Note over S: НЕ откатывать!\nПоказать пользователю
    else Чисто
        S-->>S: ✅ Integrity OK
    end
```

## Почему это безопасно

```mermaid
flowchart TD
    THREAT["Угроза: Codex\nмодифицирует код"] --> L1_BLOCK["Layer 1: Sandbox\nOS-level блокировка записи"]
    L1_BLOCK -->|обошёл sandbox| L2_BLOCK["Layer 2: Prompt\nзапрет write-команд"]
    L2_BLOCK -->|prompt injection| L3_BLOCK["Layer 3: Integrity\npre/post diff обнаружит"]
    L3_BLOCK -->|как-то прошло| L4_BLOCK["Layer 4: User\nникакого авто-применения"]

    L1_BLOCK -->|заблокировано| SAFE["✅ Безопасно"]
    L2_BLOCK -->|отклонено| SAFE
    L3_BLOCK -->|обнаружено| WARN["⚠️ Warning"]
    L4_BLOCK -->|пользователь решает| MANUAL["Ручное решение"]

    style SAFE fill:#e8f5e9
    style WARN fill:#fff3e0
    style MANUAL fill:#f3e5f5
```

- Codex **не имеет доступа** к паролям, токенам, API ключам — только к файлам в git repo
- Даже при prompt injection, OS-level sandbox не даст записать файлы
- Даже если запись произошла — integrity check обнаружит
- Даже если обнаружено — авто-откат запрещён, пользователь решает сам

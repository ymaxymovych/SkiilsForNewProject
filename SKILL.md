---
name: Setup Project
description: Universal project bootstrapper — sets up skills and AI context files in any new project. Works on Windows, Mac, Linux. Safe to share with students.
---

# 🚀 Project Setup Bootstrapper

**Один файл → повний набір AI-інструментів для проекту.**

> [!NOTE]
> Цей скіл **не залежить від ОС**. Всі файли створюються через інструменти агента, без shell-команд.

---

## Крок 0: Скануй поточний чат (ПЕРШОЧЕРГОВО)

**Перед тим як щось питати** — переглянь всю поточну розмову і знайди вже згадані дані:

| Що шукаємо      | Приклади                                          |
| --------------- | ------------------------------------------------- |
| Назва проекту   | "мій проект MyApp", "додаток для...", назва папки |
| Опис            | що будує користувач                               |
| GitHub URL      | `github.com/...`, `git@github.com:...`            |
| IP сервера      | числа типу `123.45.67.89` або hostname            |
| Домен           | `.com`, `.me`, `.ua`, `.pro` адреси               |
| Стек технологій | Next.js, Python, Node.js, Telegram, тощо          |
| SSH ключ шлях   | `~/.ssh/...`, `C:/Users/.../.ssh/...`             |

Запиши що вдалось знайти → ці поля **не питай**, вже заповни з контексту.
Питай тільки про те, чого **не знайшов** у чаті.

> [!NOTE]
> Якщо в чаті вже є GitHub: `https://github.com/username/repo` — використай це напряму.
> Якщо є IP — використай для `DEPLOY_CONFIG.md`.

---

## Крок 1: Онбординг — питай тільки про незнайдене

**Задай питання одне за одним**, чекай відповідь перед наступним:

### Питання 1

> 👋 Привіт! Я налаштую AI-помічника для твого проекту.
> **Як називається твій проект?**
> _(наприклад: MySaaSApp, TelegramBot, Portfolio)_

### Питання 2

> **Що робить цей проект?**
> _(1-2 речення. Наприклад: "Telegram-бот для нагадувань" або "Сайт-портфоліо з блогом")_

### Питання 3

> **Який стек технологій?**
> _(наприклад: Next.js + Tailwind, Python + FastAPI, Node.js + Telegram Bot API)_
> Не знаєш точно — просто скажи "поки не визначено"

### Питання 4

> **Є GitHub репозиторій для цього проекту?**
> [1] Так — ось посилання: `https://github.com/...`
> [2] Ні — ще не створений
> [3] Не знаю що це

Якщо "Так" — збережи URL. Він піде в `PROJECT_CONTEXT.md` і `session-save` зробить `git push` автоматично.
Якщо "Ні" або "Не знаю" — пропусти, можна додати пізніше.

### Питання 5

> **Буде деплой на сервер?**
> [1] Так — у мене є VPS/хостинг
> [2] Ні — тільки локальна розробка
> [3] Поки не знаю

Якщо "Так" — додатково:

> **Вкажи деталі сервера:**
>
> - IP або hostname: (наприклад: 123.45.67.89)
> - Шлях на сервері: (наприклад: /var/www/myapp)
> - Команда деплою: (наприклад: ./deploy.sh або npm run deploy)

> [!IMPORTANT]
> Збери всі відповіді перед тим як створювати файли.

---

## Крок 2: Перевір існуючу структуру

Перевір чи вже є `.ai-context/` або `.agent/skills/` в проекті:

- Якщо **є** → попередь: "Знайдено існуючу структуру. Перезаписати? (Так/Ні)"
- Якщо **нема** → продовжуй

---

## Крок 3: Створи `.ai-context/PROJECT_CONTEXT.md`

```markdown
# 🌍 PROJECT CONTEXT

## 📦 Project Info

- **Project Name**: {{PROJECT_NAME}}
- **Description**: {{PROJECT_DESCRIPTION}}
- **Tech Stack**: {{TECH_STACK}}

## 🎯 Vision & Goals

[Заповни після першого мозкового штурму з AI]

## 🏗️ Architecture

[Заповни після першої сесії розробки — структура папок, основні модулі]

## 🧠 Engineering Philosophy

1. **Verify Before Implementing**: Never assume a library/function exists. Check first.
2. **Minimal Diff**: Only change what's necessary. No mass reformatting.
3. **Reference First**: Trust `task.md` (Current Focus) over chat memory.

## 🤖 Workflow Ritual

**Start of Session:** `Виконай скіл restore-context` / `Run skill: restore-context`
**End of Session:** `Виконай скіл session-save` / `Run skill: session-save`
**Knowledge base > 50KB:** `Виконай скіл optimize-knowledge`

## 🚫 Out of Scope

[Що НЕ будуємо в цьому проекті — заповни пізніше]
```

---

## Крок 4: Створи `.ai-context/task.md`

```markdown
# Task Tracker — {{PROJECT_NAME}}

## Current Focus 🎯

**Project just initialized. Define your first task below.**

---

## Phase 1: Project Setup ✅

- [x] Initialized AI context (PROJECT_CONTEXT.md, task.md, LESSONS_LEARNED.md)
- [x] Skills installed (session-save, restore-context, optimize-knowledge, deploy)
- [ ] Define first real feature or task

## Phase 2: [First Feature Name]

- [ ] [Заповни свої задачі тут]
```

---

## Крок 5: Створи `.ai-context/LESSONS_LEARNED.md`

````markdown
# Lessons Learned — {{PROJECT_NAME}}

> База знань проекту. Поповнюється після кожної сесії через `session-save`.
> ⚠️ ТІЛЬКИ ДОДАВАТИ нові записи — ніколи не видаляти старі.

## Як додавати записи

Використовуй ТІЛЬКИ цей формат:

```markdown
- **Problem**: Короткий опис проблеми або ситуації.
  - _Solution/Rule_: Що зробили / яке правило вивели.
```
````

### Приклади правильних записів:

- **Problem**: `pnpm install` зависає на Windows через Defender.
  - _Solution/Rule_: Додати папку проекту у виключення Windows Defender. Або використовувати `--ignore-scripts`.

- **Problem**: Next.js `params` повертає Promise в версії 15+.
  - _Solution/Rule_: Завжди `await params` перед використанням: `const { id } = await params`.

- **Problem**: Telegram бот не отримував webhook після деплою.
  - _Solution/Rule_: Після зміни URL сервера потрібно перереєструвати webhook: `https://api.telegram.org/bot<TOKEN>/setWebhook?url=<NEW_URL>`.

---

## 1. 🏗️ Infrastructure & Deployment

_(поки що порожньо)_

## 2. 🎨 Frontend & UI

_(поки що порожньо)_

## 3. 🧠 AI & Integrations

_(поки що порожньо)_

## 4. 🛡️ Backend & Database

_(поки що порожньо)_

## 5. 🚨 Bugs & Workarounds

_(поки що порожньо)_

````

---

## Крок 6: Створи `.ai-context/DEPLOY_CONFIG.md` (тільки якщо є деплой)

```markdown
# 🚀 Deployment Configuration
# ⚠️ Цей файл в .gitignore — він не потрапить в GitHub

## SSH / Access

- **SERVER**: {{SERVER_IP}}
- **SSH_KEY**: ~/.ssh/id_ed25519
- **SERVER_PASSWORD**: {{PASSWORD_IF_NO_SSH}}  ← видали якщо не використовуєш

## App Config

- **WORKING_DIR**: {{WORKING_DIR}}
- **DEPLOY_SCRIPT**: ./deploy.sh
- **DOMAIN**: {{DOMAIN}}

## Notes

- [Специфічні нотатки по деплою цього проекту]
````

> [!CAUTION]
> **Одразу після створення файлу** — виконай ці два кроки:
>
> **1.** Додай в `.gitignore` (пошукай чи вже є `.gitignore`, якщо є — дописати рядок, якщо ні — створити):
>
> ```
> # Secret deploy config — never commit
> .ai-context/DEPLOY_CONFIG.md
> ```
>
> **2.** Перевір що файл захищений:
>
> ```bash
> git status
> ```
>
> `DEPLOY_CONFIG.md` **не повинен** фігурувати в списку. Якщо фігурує — `.gitignore` не спрацював, зупинись і виправ.

Якщо деплою немає — пропусти цей крок повністю.

---

## Крок 7: Встанови скіли в `.agent/skills/`

Створи наступні 4 файли:

### `.agent/skills/session-save/SKILL.md`

````markdown
---
name: Session Save
description: Save session state before shutdown — update tasks, capture knowledge, commit code.
---

# 💾 Session Save Protocol

Виконуй в кінці кожної робочої сесії.

## Step 1: Update Task Tracker

Відкрий `.ai-context/task.md`:

1. Відміть зроблене `[x]`, незавершене `[/]`.
2. **ОБОВ'ЯЗКОВО** оновити **"Current Focus"** — ОДНЕ речення про наступний крок.

## Step 2: Capture Knowledge

Чи з'явились нові уроки за цю сесію? (нові баги, workarounds, несподівані обмеження)

Якщо **так** — дописуй в `.ai-context/LESSONS_LEARNED.md` у відповідну секцію:

```markdown
- **Problem**: Короткий опис.
  - _Solution/Rule_: Рішення або правило.
```

> [!CAUTION]
> **НІКОЛИ** не видаляй старі записи і не переписуй файл. Тільки **дописуй** нові.

Перевір розмір файлу. Якщо > **50 КБ** — повідом користувача:

> "⚠️ LESSONS_LEARNED перевищив 50 КБ. Запусти `optimize-knowledge`."

## Step 3: Git Commit

```bash
git diff --stat
git add -A
git commit -m "wip: <scope> — <що зроблено, що далі>"
```

Приклад хорошого коміту: `wip: auth — login done, password reset next`

## Step 4: Summary

```
✅ Сесія збережена.
📋 task.md: оновлено. Current Focus: <...>
📚 LESSONS_LEARNED: N нових записів
💾 Git: <hash>
```

---

| Action          | Session Save                    | Restore Context    |
| --------------- | ------------------------------- | ------------------ |
| task.md         | Update `[x]`, set Current Focus | Read Current Focus |
| LESSONS_LEARNED | Append new entries              | Read for context   |
| git             | `add -A && commit`              | `log --oneline -5` |
````

### `.agent/skills/restore-context/SKILL.md`

````markdown
---
name: Restore Context
description: Restore mental context at session start. Read project state, tasks, and knowledge base.
---

# 🔄 Restore Context Protocol

Виконуй на початку кожної нової сесії.

## Step 1: Read Project State

```
view_file: .ai-context/task.md
view_file: .ai-context/PROJECT_CONTEXT.md
```

Фокус: "Current Focus" та стан поточної фази.

## Step 2: Check Git State

```bash
git log --oneline -5
git status
```

## Step 3: Consult Knowledge Base

```
view_file: .ai-context/LESSONS_LEARNED.md
```

Мета: згадати ключові обмеження та минулі помилки.

## Step 4: Check Implementation Plan (якщо є)

Якщо є незавершена задача в PLANNING:

```
view_file: .ai-context/implementation_plan.md
```

## Step 5: Check Deploy Config (якщо задача серверна)

```
view_file: .ai-context/DEPLOY_CONFIG.md
```

## Step 6: Output Summary

```
✅ Контекст відновлено.
📋 Current Focus: <...>
💾 Останній коміт: <hash> — <message>
🧠 Уроків в базі знань: N
🎯 Наступний крок: <...>
```
````

### `.agent/skills/optimize-knowledge/SKILL.md`

````markdown
---
name: Optimize Knowledge
description: Periodic cleanup of LESSONS_LEARNED.md — merge duplicates, archive stale entries. Run when > 50 KB.
---

# 🧹 Knowledge Optimization Protocol

Запускай вручну коли `.ai-context/LESSONS_LEARNED.md` > 50 КБ.

> [!CAUTION]
> Нічого не видаляється. Все переміщується в архів.

## Step 1: Measure

Перевір розмір файлу. Якщо < 50 КБ — зупинись.

## Step 2: Backup

```
copy: .ai-context/LESSONS_LEARNED.md → .ai-context/LESSONS_LEARNED.backup.md
```

## Step 3: Analyze

Знайди:

- **Дублікати** — одна проблема записана кілька разів
- **Застарілі** — стосуються видалених систем
- **Verbose** — можна скоротити без втрати змісту

## Step 4: Optimize

- Дублікати → об'єднай (залишай найповніший)
- Застарілі → перемісти в `.ai-context/archive/LESSONS_ARCHIVE.md`
- Verbose → скороти

## Step 5: Report & Cleanup

```
🧹 До: X рядків / Y КБ → Після: A рядків / B КБ
Merged: N | Archived: M
```

Запитай: "Видалити backup?"
````

### `.agent/skills/deploy/SKILL.md`

````markdown
---
name: Deploy
description: Deploy project to server. Reads config from DEPLOY_CONFIG.md.
---

# 🚀 Deployment Protocol

## Step 1: Load Config

```
view_file: .ai-context/DEPLOY_CONFIG.md
```

## Step 2: Pre-checks

```bash
git status && git push
```

Переконайся що всі зміни запушені перед деплоєм.

## Step 3: Execute

```bash
ssh -i <SSH_KEY> -o StrictHostKeyChecking=no <SERVER> "cd <WORKING_DIR> && <DEPLOY_SCRIPT>"
```

## Step 4: Verify

Перевір результат і повідом користувача.

> Немає DEPLOY_CONFIG.md? Запусти `setup-project`.
````

---

## Крок 8: Створи `.agent/skills/INSTRUCTIONS.md`

```markdown
# 🤖 AI Skills — Quick Reference

| Skill                  | Command                           | When                    |
| ---------------------- | --------------------------------- | ----------------------- |
| **Restore Context**    | `Виконай скіл restore-context`    | Start of session        |
| **Session Save**       | `Виконай скіл session-save`       | End of session          |
| **Optimize Knowledge** | `Виконай скіл optimize-knowledge` | LESSONS_LEARNED > 50 KB |
| **Deploy**             | `Виконай скіл deploy`             | Deploy to server        |
| **Setup Project**      | `Виконай скіл setup-project`      | New project init        |

English: `Run skill: <name>`

## Workflow
```

🚀 START → restore-context → Work → session-save → 💾 END

```

## File Structure

```

.ai-context/
├── PROJECT_CONTEXT.md — project vision, architecture, rules
├── task.md — current tasks and focus
├── LESSONS_LEARNED.md — knowledge base (append-only)
└── DEPLOY_CONFIG.md — server credentials (⚠️ add to .gitignore)

```

```

---

## Крок 9: Фінальний звіт

```
✅ {{PROJECT_NAME}} ініціалізовано!

📁 Структура:
  .ai-context/
  ├── PROJECT_CONTEXT.md  ✅
  ├── task.md             ✅
  ├── LESSONS_LEARNED.md  ✅ (з прикладами формату)
  └── DEPLOY_CONFIG.md    ✅/⏭️

  .agent/skills/
  ├── session-save/       ✅
  ├── restore-context/    ✅
  ├── optimize-knowledge/ ✅
  ├── deploy/             ✅
  └── setup-project/      ✅

⚠️  Не забудь:
  - Якщо є DEPLOY_CONFIG.md з реальними даними → додай у .gitignore
  - Заповни "Vision & Goals" в PROJECT_CONTEXT.md

🎯 Перший крок: скажи мені що будемо будувати сьогодні!
```

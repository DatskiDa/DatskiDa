<div align="center">

# Matthew

**Open to Data Engineer and Middle Python Developer roles** · [Русская версия](#русская-версия)

Moscow · Remote, hybrid or on-site · English B1

I build data pipelines and Telegram bots in **Python**, my primary language. I use **SQL** at an advanced level to build reporting tables and check that sales totals match across processing stages.

[![Скачать резюме (PDF, RU)](https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C%20%D1%80%D0%B5%D0%B7%D1%8E%D0%BC%D0%B5-PDF%20RU-006C69?style=for-the-badge)](https://github.com/DatskiDa/DatskiDa/raw/refs/heads/main/assets/Matthew-CV-RU.pdf) [![Download CV (PDF, EN)](https://img.shields.io/badge/Download%20CV-PDF%20EN-132A43?style=for-the-badge)](https://github.com/DatskiDa/DatskiDa/raw/refs/heads/main/assets/Matthew-CV-EN.pdf)

<p align="center"><a href="https://t.me/datskida"><img src="https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://www.figma.com/@Datski"><img src="https://img.shields.io/badge/Figma-24292F?style=for-the-badge&logo=figma&logoColor=white" alt="Figma Community"></a>
  <br>
  <a href="mailto:datskida.dev@gmail.com"><img src="https://img.shields.io/badge/Work_Email-164C9A?style=for-the-badge&logo=gmail&logoColor=white" alt="Work email — datskida.dev@gmail.com"></a>
  <a href="https://www.instagram.com/datski_da/"><img src="https://img.shields.io/badge/Instagram-C13584?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://x.com/Datskeee"><img src="https://img.shields.io/badge/X-24292F?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)"></a>
  <img src="https://img.shields.io/badge/Discord-datski__da-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord: datski_da">
</p>

## Technical skills

<table align="center">
  <tr>
    <th align="center">Area</th>
    <th align="center">Tools and experience</th>
  </tr>
  <tr>
    <td align="center">Data processing</td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="30" height="30" alt="Python" title="Python"> &nbsp; <img src="https://cdn.simpleicons.org/pandas/8289df" width="30" height="30" alt="pandas" title="pandas"> &nbsp; <img src="https://cdn.simpleicons.org/apachearrow/ee8536" width="30" height="30" alt="PyArrow" title="PyArrow"><br>CSV validation, Parquet export</td>
  </tr>
  <tr>
    <td align="center">Databases</td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/azuresqldatabase/azuresqldatabase-original.svg" width="30" height="30" alt="SQL" title="SQL"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="30" height="30" alt="PostgreSQL" title="PostgreSQL"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlite/sqlite-original.svg" width="30" height="30" alt="SQLite" title="SQLite"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg" width="30" height="30" alt="MySQL" title="MySQL"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/duckdb/duckdb-original.svg" width="30" height="30" alt="DuckDB" title="DuckDB"><br>upserts and reporting queries</td>
  </tr>
  <tr>
    <td align="center">Pipelines</td>
    <td align="center"><img src="assets/dbt.svg" width="30" height="30" alt="dbt" title="dbt"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/apacheairflow/apacheairflow-original.svg" width="30" height="30" alt="Apache Airflow" title="Apache Airflow"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="30" height="30" alt="Docker Compose" title="Docker Compose"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg" width="30" height="30" alt="GitHub Actions" title="GitHub Actions"><br>scheduling and data tests</td>
  </tr>
  <tr>
    <td align="center">Application development</td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="30" height="30" alt="TypeScript" title="TypeScript"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="30" height="30" alt="React" title="React"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/flutter/flutter-original.svg" width="30" height="30" alt="Flutter" title="Flutter"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/dart/dart-original.svg" width="30" height="30" alt="Dart" title="Dart"> &nbsp; <img src="https://cdn.simpleicons.org/rust/9099a5" width="30" height="30" alt="Rust" title="Rust"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="30" height="30" alt="Git" title="Git"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="30" height="30" alt="Linux" title="Linux"></td>
  </tr>
</table>

</div>

## [Atlas](https://github.com/DatskiDa/atlas)

I built a daily GitHub project discovery pipeline and local web radar in **Python**, **SQLite**, and **FastAPI** — split into ingestion (`Voyager`), contract validation (`Compass`), and storage/analytics (`Atlas`).

- Tracks daily star snapshots by immutable `repo_id` using SQL window functions to compute 24-hour growth, missing days, and repository renames without duplicate rows on reruns.
- Includes a multi-profile Discovery Engine with noise filtering, isolated OSV dependency and Windows AMSI release checks bound to commit SHA, a FastAPI web UI, and 76 automated tests running in GitHub Actions CI (Linux & Windows).

[Architecture](https://github.com/DatskiDa/atlas/blob/HEAD/ARCHITECTURE.md) · [SQLite storage & SQL](https://github.com/DatskiDa/atlas/blob/HEAD/src/atlas/storage.py) · [FastAPI Web UI](https://github.com/DatskiDa/atlas/blob/HEAD/src/atlas/web.py) · [CI workflow](https://github.com/DatskiDa/atlas/blob/HEAD/.github/workflows/ci.yml)

## Projects with [Little Hackathons](https://github.com/Little-hackathons)

<details>
<summary><strong>Telegram Exam Trainer</strong> · Python / Rust</summary>

A Telegram study bot based on [nogcoJlHyx’s original project](https://github.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation). Students answer questions from an exam bank, see the reference answer and an explanation after each attempt, and get a score at the end. Multiple-choice and simple numerical answers are checked against predefined rules. Open-ended answers are evaluated by a local checking service.

**What I added to the Python fork**

- **Progress in SQLite.** `/resume` picks up at the current question, even after a restart.
- **Practice missed questions.** `/mistakes` starts a session with questions that were answered incorrectly on the latest attempt. A correct answer clears that question from the review list.
- **Retry interrupted checks.** If the checking service is unavailable, the bot saves the original answer and keeps the current score. `/retry` checks the same answer again.

The **Rust port** uses Tokio, reqwest, and rusqlite. It can reuse both the question bank (`questions.json`) and the progress database (`progress.sqlite3`) from the Python version.

<a href="https://raw.githubusercontent.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation/HEAD/assets/demo.png"><img src="https://raw.githubusercontent.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation/HEAD/assets/demo.png" alt="Telegram chat showing an exam question, an incorrect answer, and the bot’s explanation" width="480"></a>

</details>

I added SQLite progress tracking, practice for missed questions and retries that preserve answers when the grading service is down.  
[Python fork](https://github.com/Little-hackathons/Local-LLM-Telegram-Bot-xam-preparation) · [Rust port](https://github.com/Little-hackathons/Local-LLM-Telegram-Bot-xam-preparation-rust)

---

<details>
<summary><strong>Beyond the Tower</strong> · TypeScript / React</summary>

**Beyond the Tower** is a story-driven 2D browser game I'm building with my team. It follows Oleg, a 15-year-old student who is unsure what career to pursue. A cell tower on his way to school gets him curious about how mobile networks work and leads him to an internship with a telecom engineer.

**Release Beta** expands the original MVP from one storyline and three engineering cases to eight questionnaire-based story branches and ten interactive engineering simulations, with three internship days per playthrough.

- **Mobile networks:** antenna alignment, restoring calls, and commissioning a base station.
- **Network infrastructure:** home Wi-Fi, DHCP, central node outages, and traffic congestion.
- **Fiber optics:** locating cable faults, cleaning optical connectors, and planning connections for new homes.

The game features pixel-art visuals, three browser-based save slots, desktop and mobile controls, and a developer mode for launching any scene or engineering case directly.

**Stack:** TypeScript, React, Zustand, Vite, Web Audio API.

| Main menu | Family dinner |
| :---: | :---: |
| ![Main menu](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/menu.jpg) | ![Family dinner](https://raw.githubusercontent.com/Little-hackathons/.github/main/profile/assets/beyond-dining-room.webp) |
| **Career guidance center** | **Engineer’s workstation** |
| ![Career guidance center](https://raw.githubusercontent.com/Little-hackathons/.github/main/profile/assets/beyond-hall.webp) | ![Engineer’s workstation](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-02/workplace.webp) |
| **Telecom office** | **Internship finale** |
| ![Telecom office](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-05/office.webp) | ![Internship finale](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/ending.jpg) |

</details>

I co-developed a browser game about a telecom internship. The beta includes eight story branches and ten engineering simulations.  
[Play in your browser](https://little-hackathons.github.io/telecom-intern-release-beta/) · [Repository](https://github.com/Little-hackathons/telecom-intern-release-beta) · [Presentation (PDF)](https://github.com/Little-hackathons/telecom-intern-release-beta/blob/HEAD/presentation/za-predelami-vyshki.pdf)

---

<details>
<summary><strong>Minder</strong> · Flutter / Dart</summary>

An offline-first personal planner for Windows and Android based on [VasinAlexander’s original Android app](https://github.com/VasinAlexander/Minder). It brings daily focus (“Nine Things” 1-3-5), quick capture, timed checklists, the Eisenhower matrix, and Kanban boards into one local app—no accounts or cloud required.

**What I built in 1.2.0**

- **Windows desktop version** with adaptive sidebar navigation, window menus, and a global `Ctrl+Shift+M` hotkey for instant quick capture.
- **Inbox & triage flow** with calendar scheduling, archive, trash, and one-click transfer into lists, Kanban, matrix, or the daily plan without duplicates.
- **Desktop & mobile UI redesign** including the sunrise daily-progress banner, compact cards, redesigned phone bottom navigation, and R8 split-ABI Android builds.

**Stack:** Flutter, Dart, Riverpod, go_router, Isar.

| Home (Windows) | Inbox (Windows) |
| :---: | :---: |
| ![Home on Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-home.png) | ![Inbox on Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-inbox.png) |
| **Nine Things 1-3-5 (Windows)** | **Eisenhower Matrix (Windows)** |
| ![Nine Things on Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-nine.png) | ![Eisenhower Matrix on Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-matrix.png) |

| Home (Android) | Matrix (Android) | Kanban (Android) |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-home.png" width="220" alt="Home on Android"> | <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-matrix.png" width="220" alt="Matrix on Android"> | <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-kanban.png" width="220" alt="Kanban on Android"> |

</details>

I built the Windows version of this offline planner and redesigned the desktop and Android interfaces for release 1.2.0.  
[Download v1.2.0](https://github.com/Little-hackathons/Minder/releases/tag/v1.2.0) · [Repository](https://github.com/Little-hackathons/Minder) · [Original by VasinAlexander](https://github.com/VasinAlexander/Minder)

[Public repositories](https://github.com/DatskiDa?tab=repositories) · [Little Hackathons](https://github.com/Little-hackathons)

## Education

**IThub College, Moscow** · Data Engineering · Second year  
Department of Programming and IT Product Management

<p align="center"><img src="assets/ithub-dark-slim.gif" width="100%" alt="Animated IThub logo"></p>

## GitHub

[![Public repositories](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FDatskiDa&query=%24.public_repos&label=public%20repos&color=3979bd)](https://github.com/DatskiDa?tab=repositories)
[![Followers](https://img.shields.io/github/followers/DatskiDa?style=flat)](https://github.com/DatskiDa?tab=followers)

![GitHub contribution calendar / График активности на GitHub](assets/activity.svg)

## Русская версия

<details>
<summary>Профиль на русском</summary>

<div align="center">

# Матвей

**Ищу работу на позиции Data Engineer или Middle Python Developer**

Москва · Удалённо, гибрид или офис · Английский B1

Мой основной язык — **Python**. На нём я пишу пайплайны обработки данных и Telegram-ботов. Владею **SQL** на продвинутом уровне. Строю витрины данных и сверяю выручку на разных этапах загрузки.

[![Скачать резюме (PDF, RU)](https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C%20%D1%80%D0%B5%D0%B7%D1%8E%D0%BC%D0%B5-PDF%20RU-006C69?style=for-the-badge)](https://github.com/DatskiDa/DatskiDa/raw/refs/heads/main/assets/Matthew-CV-RU.pdf) [![Download CV (PDF, EN)](https://img.shields.io/badge/Download%20CV-PDF%20EN-132A43?style=for-the-badge)](https://github.com/DatskiDa/DatskiDa/raw/refs/heads/main/assets/Matthew-CV-EN.pdf)

<p align="center"><a href="https://t.me/datskida"><img src="https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://www.figma.com/@Datski"><img src="https://img.shields.io/badge/Figma-24292F?style=for-the-badge&logo=figma&logoColor=white" alt="Figma Community"></a>
  <br>
  <a href="mailto:datskida.dev@gmail.com"><img src="https://img.shields.io/badge/%D0%A0%D0%B0%D0%B1%D0%BE%D1%87%D0%B0%D1%8F%20%D0%BF%D0%BE%D1%87%D1%82%D0%B0-164C9A?style=for-the-badge&logo=gmail&logoColor=white" alt="Рабочая почта — datskida.dev@gmail.com"></a>
  <a href="https://www.instagram.com/datski_da/"><img src="https://img.shields.io/badge/Instagram-C13584?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://x.com/Datskeee"><img src="https://img.shields.io/badge/X-24292F?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)"></a>
  <img src="https://img.shields.io/badge/Discord-datski__da-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord: datski_da">
</p>

## Технические навыки

<table align="center">
  <tr>
    <th align="center">Направление</th>
    <th align="center">Инструменты и опыт</th>
  </tr>
  <tr>
    <td align="center">Обработка данных</td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="30" height="30" alt="Python" title="Python"> &nbsp; <img src="https://cdn.simpleicons.org/pandas/8289df" width="30" height="30" alt="pandas" title="pandas"> &nbsp; <img src="https://cdn.simpleicons.org/apachearrow/ee8536" width="30" height="30" alt="PyArrow" title="PyArrow"><br>проверка CSV и выгрузка в Parquet</td>
  </tr>
  <tr>
    <td align="center">Базы данных</td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/azuresqldatabase/azuresqldatabase-original.svg" width="30" height="30" alt="SQL" title="SQL"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="30" height="30" alt="PostgreSQL" title="PostgreSQL"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlite/sqlite-original.svg" width="30" height="30" alt="SQLite" title="SQLite"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg" width="30" height="30" alt="MySQL" title="MySQL"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/duckdb/duckdb-original.svg" width="30" height="30" alt="DuckDB" title="DuckDB"><br>обновление записей и аналитические запросы</td>
  </tr>
  <tr>
    <td align="center">Пайплайны</td>
    <td align="center"><img src="assets/dbt.svg" width="30" height="30" alt="dbt" title="dbt"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/apacheairflow/apacheairflow-original.svg" width="30" height="30" alt="Apache Airflow" title="Apache Airflow"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="30" height="30" alt="Docker Compose" title="Docker Compose"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg" width="30" height="30" alt="GitHub Actions" title="GitHub Actions"><br>запуск по расписанию и тесты данных</td>
  </tr>
  <tr>
    <td align="center">Разработка приложений</td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="30" height="30" alt="TypeScript" title="TypeScript"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="30" height="30" alt="React" title="React"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/flutter/flutter-original.svg" width="30" height="30" alt="Flutter" title="Flutter"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/dart/dart-original.svg" width="30" height="30" alt="Dart" title="Dart"> &nbsp; <img src="https://cdn.simpleicons.org/rust/9099a5" width="30" height="30" alt="Rust" title="Rust"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="30" height="30" alt="Git" title="Git"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="30" height="30" alt="Linux" title="Linux"></td>
  </tr>
</table>

</div>

## [Atlas](https://github.com/DatskiDa/atlas)

Разработал ежедневный пайплайн обнаружения полезных open-source проектов GitHub и локальный веб-интерфейс на **Python**, **SQLite** и **FastAPI** с разделением на загрузку (`Voyager`), валидацию контракта (`Compass`) и аналитику (`Atlas`).

- Сохраняет ежедневные снимки по постоянному `repo_id` и через оконные функции SQL считает суточный прирост звёзд, пропуски наблюдений и переименования без дублей при повторных запусках.
- Включает Discovery Engine с фильтром шума, изолированную проверку зависимостей через OSV и файлов релиза через Windows AMSI с привязкой к SHA коммита, веб-интерфейс на FastAPI и 76 автотестов в GitHub Actions CI (Linux и Windows).

[Архитектура](https://github.com/DatskiDa/atlas/blob/HEAD/ARCHITECTURE.md) · [Хранилище и SQL](https://github.com/DatskiDa/atlas/blob/HEAD/src/atlas/storage.py) · [Веб-интерфейс FastAPI](https://github.com/DatskiDa/atlas/blob/HEAD/src/atlas/web.py) · [CI-пайплайн](https://github.com/DatskiDa/atlas/blob/HEAD/.github/workflows/ci.yml)

## Проекты с командой [Little Hackathons](https://github.com/Little-hackathons)

<details>
<summary><strong>Тренажёр к экзамену в Telegram</strong> · Python / Rust</summary>

Учебный бот на основе [проекта nogcoJlHyx](https://github.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation). Ученик отвечает на вопросы из экзаменационного банка, после каждого ответа видит эталон и пояснение, а в конце получает итоговый балл. Вопросы с выбором вариантов и простые числовые ответы проверяются по заданным правилам. Развёрнутые ответы оценивает локальный сервис проверки.

**Что я добавил в форк на Python**

- **Сохранение прогресса в SQLite.** Команда `/resume` возвращает к текущему вопросу даже после перезапуска.
- **Работа над ошибками.** Команда `/mistakes` открывает тренировку по вопросам, на которые в последний раз ответили неверно. Правильный ответ убирает вопрос из списка повторения.
- **Повторная проверка при сбое.** Если сервис недоступен, бот сохраняет исходный ответ и балл остаётся прежним. Команда `/retry` проверяет тот же ответ ещё раз.

В **порте на Rust** используются Tokio, reqwest и rusqlite. Он поддерживает тот же банк вопросов (`questions.json`) и ту же базу прогресса (`progress.sqlite3`), что и версия на Python.

<a href="https://raw.githubusercontent.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation/HEAD/assets/demo.png"><img src="https://raw.githubusercontent.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation/HEAD/assets/demo.png" alt="Диалог в Telegram с экзаменационным вопросом, неверным ответом и пояснением бота" width="480"></a>

</details>

Добавил сохранение прогресса в SQLite, тренировку по ошибкам и повторную проверку без потери ответа при сбое сервиса.  
[Форк на Python](https://github.com/Little-hackathons/Local-LLM-Telegram-Bot-xam-preparation) · [Порт на Rust](https://github.com/Little-hackathons/Local-LLM-Telegram-Bot-xam-preparation-rust)

---

<details>
<summary><strong>За пределами вышки</strong> · TypeScript / React</summary>

Мы с командой делаем сюжетную 2D-игру для браузера. Её герой, 15-летний Олег, пока не знает, кем хочет стать. По дороге в школу он замечает вышку связи, начинает разбираться в работе мобильных сетей и попадает на стажировку к телеком-инженеру.

**Release Beta** расширяет первоначальный MVP: вместо одной сюжетной ветки и трёх инженерных кейсов доступны восемь веток по результатам анкеты и десять интерактивных инженерных задач. Каждое прохождение включает три дня стажировки.

- **Мобильные сети:** настройка антенны, восстановление звонков и запуск базовой станции.
- **Сетевая инфраструктура:** домашний Wi-Fi, DHCP, аварии центрального узла и перегрузка канала.
- **Оптоволокно:** поиск обрыва, очистка оптических коннекторов и проектирование подключения новых домов.

В игре есть пиксельная графика, три слота сохранения в браузере, управление на ПК и телефоне, а также режим разработчика для прямого запуска любой сцены или инженерного кейса.

**Стек:** TypeScript, React, Zustand, Vite, Web Audio API.

| Главное меню | Семейный ужин |
| :---: | :---: |
| ![Главное меню](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/menu.jpg) | ![Семейный ужин](https://raw.githubusercontent.com/Little-hackathons/.github/main/profile/assets/beyond-dining-room.webp) |
| **Центр профориентации** | **Рабочее место инженера** |
| ![Центр профориентации](https://raw.githubusercontent.com/Little-hackathons/.github/main/profile/assets/beyond-hall.webp) | ![Рабочее место инженера](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-02/workplace.webp) |
| **Офис связи** | **Финал стажировки** |
| ![Офис связи](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-05/office.webp) | ![Финал стажировки](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/ending.jpg) |

</details>

Вместе с командой разработал браузерную игру о стажировке у инженера связи. В бета-версии 8 сюжетных веток и 10 инженерных задач.  
[Играть в браузере](https://little-hackathons.github.io/telecom-intern-release-beta/) · [Репозиторий](https://github.com/Little-hackathons/telecom-intern-release-beta) · [Презентация PDF](https://github.com/Little-hackathons/telecom-intern-release-beta/blob/HEAD/presentation/za-predelami-vyshki.pdf)

---

<details>
<summary><strong>Minder</strong> · Flutter / Dart</summary>

Личный офлайн-планировщик для Windows и Android на базе [исходного Android-приложения VasinAlexander](https://github.com/VasinAlexander/Minder). Объединяет быструю запись во «Входящие», план дня «Девять дел» (1-3-5), списки с таймингами, матрицу Эйзенхауэра и канбан-доски — без аккаунтов и интернета.

**Что я сделал в релизе 1.2.0**

- **Версию для Windows** с адаптивной боковой навигацией, оконными меню и глобальной горячей клавишей `Ctrl+Shift+M` для быстрой записи из любого окна.
- **Раздел «Входящие» и пошаговый разбор** с календарём, архивом, корзиной и переносом записей в списки, канбан, матрицу и план дня без дублирования.
- **Редизайн для ПК и телефона** с пейзажем и прогрессом дня на главной, компактными карточками, обновлённой нижней навигацией и облегчёнными Android split-APK с R8.

**Стек:** Flutter, Dart, Riverpod, go_router, Isar.

| Главная (Windows) | Входящие (Windows) |
| :---: | :---: |
| ![Главная на Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-home.png) | ![Входящие на Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-inbox.png) |
| **Девять дел 1-3-5 (Windows)** | **Матрица Эйзенхауэра (Windows)** |
| ![Девять дел на Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-nine.png) | ![Матрица на Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-matrix.png) |

| Главная (Android) | Матрица (Android) | Канбан (Android) |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-home.png" width="220" alt="Главная на Android"> | <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-matrix.png" width="220" alt="Матрица на Android"> | <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-kanban.png" width="220" alt="Канбан на Android"> |

</details>

К релизу 1.2.0 разработал Windows-версию офлайн-планировщика и обновил интерфейсы для ПК и Android.  
[Скачать v1.2.0](https://github.com/Little-hackathons/Minder/releases/tag/v1.2.0) · [Репозиторий](https://github.com/Little-hackathons/Minder) · [Оригинал от VasinAlexander](https://github.com/VasinAlexander/Minder)

[Публичные репозитории](https://github.com/DatskiDa?tab=repositories) · [Little Hackathons](https://github.com/Little-hackathons)

## Образование

**Колледж IThub, Москва** · Инженерия данных · 2-й курс  
Кафедра программирования и управления ИТ-продуктом

<p align="center"><img src="assets/ithub-dark-slim.gif" width="100%" alt="Анимированный логотип IThub"></p>

</details>

# Hi, I'm Matthew

**Data Engineer · Full-stack Developer** · Moscow · IThub College · [Русская версия](#русская-версия)

**Python** is my primary programming language. I have advanced **SQL** skills and I’m learning to build data pipelines. I develop Beyond the Tower and maintain Minder 1.2.0 with Little Hackathons.

[Telegram](https://t.me/datskida) · [Email](mailto:matveymelnikov0909@gmail.com) · [Little Hackathons](https://github.com/Little-hackathons)

<details>
<summary>More about me & contact links</summary>

I'm 17 and in my second year studying Data Engineering in the Department of Programming and IT Product Management at IThub College in Moscow. My interests span web interfaces, backend services, and the data pipelines behind them.

*IThub’s unofficial Chief Vibe Coder 😎*

<p align="center"><a href="https://t.me/datskida"><img src="https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:matveymelnikov0909@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
  <a href="https://www.figma.com/@Datski"><img src="https://img.shields.io/badge/Figma-24292F?style=for-the-badge&logo=figma&logoColor=white" alt="Figma Community"></a>
  <br>
  <a href="mailto:melnikovme25@st.ithub.ru"><img src="https://img.shields.io/badge/IThub_Mail-164C9A?style=for-the-badge&logo=maildotru&logoColor=white" alt="IThub Mail"></a>
  <a href="https://www.instagram.com/datski_da/"><img src="https://img.shields.io/badge/Instagram-C13584?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://x.com/G12967290Games"><img src="https://img.shields.io/badge/X-24292F?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)"></a>
  <img src="https://img.shields.io/badge/Discord-datski__da-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord: datski_da">
</p>

<p align="center"><img src="assets/ithub-dark-slim.gif" width="100%" alt="Animated IThub logo"></p>

</details>

## Tech stack

| Area | Languages & tools |
| --- | --- |
| Data | **Python**, **SQL**, MySQL, SQLite |
| Frontend | TypeScript, JavaScript, React, Next.js, Vite, HTML5, CSS3 |
| Backend | Python, Node.js, PHP |
| Mobile & desktop | Flutter, Dart |
| Other languages | Rust, Java, C, C++, C# |
| Tools & design | Git, GitHub, GitLab, Linux, Mocha, Figma, Canva |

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

A study bot that tracks progress in SQLite and revisits missed questions.  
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

A browser game about a telecom internship.  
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

An offline planner for Windows and Android.  
[Download v1.2.0](https://github.com/Little-hackathons/Minder/releases/tag/v1.2.0) · [Repository](https://github.com/Little-hackathons/Minder) · [Original by VasinAlexander](https://github.com/VasinAlexander/Minder)

[Public repositories](https://github.com/DatskiDa?tab=repositories) · [Little Hackathons](https://github.com/Little-hackathons)

## GitHub

[![Public repositories](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FDatskiDa&query=%24.public_repos&label=public%20repos&color=3979bd)](https://github.com/DatskiDa?tab=repositories)
[![Followers](https://img.shields.io/github/followers/DatskiDa?style=flat)](https://github.com/DatskiDa?tab=followers)

![GitHub contribution calendar / График активности на GitHub](assets/activity.svg)

## Русская версия

<details>
<summary>Профиль на русском</summary>

# Привет, я Матвей

**Инженер данных · Full-stack разработчик** · Москва · IThub College

Мой основной язык программирования — **Python**. Владею **SQL** на продвинутом уровне. Учусь строить пайплайны обработки данных. В команде Little Hackathons разрабатываю «За пределами вышки» и поддерживаю Minder 1.2.0.

[Telegram](https://t.me/datskida) · [Email](mailto:matveymelnikov0909@gmail.com) · [Little Hackathons](https://github.com/Little-hackathons)

<details>
<summary>Обо мне и другие контакты</summary>

Мне 17 лет, я на втором курсе по направлению «Инженерия данных» (Data Engineering) на кафедре «Программирование и управление ИТ-продуктом» в колледже IThub в Москве. Мне интересны веб-интерфейсы, серверная разработка и конвейеры обработки данных.

*Неофициально главный вайбкодер Айтихаба 😎*

<p align="center"><a href="https://t.me/datskida"><img src="https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:matveymelnikov0909@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
  <a href="https://www.figma.com/@Datski"><img src="https://img.shields.io/badge/Figma-24292F?style=for-the-badge&logo=figma&logoColor=white" alt="Figma Community"></a>
  <br>
  <a href="mailto:melnikovme25@st.ithub.ru"><img src="https://img.shields.io/badge/IThub_Mail-164C9A?style=for-the-badge&logo=maildotru&logoColor=white" alt="IThub Mail"></a>
  <a href="https://www.instagram.com/datski_da/"><img src="https://img.shields.io/badge/Instagram-C13584?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://x.com/G12967290Games"><img src="https://img.shields.io/badge/X-24292F?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)"></a>
  <img src="https://img.shields.io/badge/Discord-datski__da-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord: datski_da">
</p>

<p align="center"><img src="assets/ithub-dark-slim.gif" width="100%" alt="Анимированный логотип IThub"></p>

</details>

## Технологии

| Направление | Языки и инструменты |
| --- | --- |
| Данные | **Python**, **SQL**, MySQL, SQLite |
| Frontend | TypeScript, JavaScript, React, Next.js, Vite, HTML5, CSS3 |
| Backend | Python, Node.js, PHP |
| Мобильные и десктопные приложения | Flutter, Dart |
| Другие языки | Rust, Java, C, C++, C# |
| Инструменты и дизайн | Git, GitHub, GitLab, Linux, Mocha, Figma, Canva |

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

Бот с разбором ошибок и сохранением прогресса в SQLite.  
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

Браузерная игра о стажировке у инженера связи.  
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

Офлайн-планировщик для Windows и Android.  
[Скачать v1.2.0](https://github.com/Little-hackathons/Minder/releases/tag/v1.2.0) · [Репозиторий](https://github.com/Little-hackathons/Minder) · [Оригинал от VasinAlexander](https://github.com/VasinAlexander/Minder)

[Публичные репозитории](https://github.com/DatskiDa?tab=repositories) · [Little Hackathons](https://github.com/Little-hackathons)

</details>

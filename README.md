<p align="center">
  <img src="./assets/banner.svg" alt="sezzynq — проекты для Windows" width="100%" />
</p>

<h1 align="center">sezzynq</h1>

<p align="center">
  <strong>Делаю проекты для Windows — от сетевых утилит до оптимизации системы.</strong><br />
  Обычный пользователь, который любит доводить вещи до удобного состояния:<br />
  чтобы сеть работала, ПК не тормозил, а интерфейс не мешал.
</p>

<p align="center">
  <a href="https://github.com/sezzynqq/netlyfly"><img src="https://img.shields.io/badge/Netlyfly-%D0%B3%D0%BB%D0%B0%D0%B2%D0%BD%D1%8B%D0%B9%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-6D5EF5?style=flat-square" alt="Netlyfly" /></a>
  <a href="https://github.com/sezzynqq/netlyfly/releases/latest"><img src="https://img.shields.io/github/v/release/sezzynqq/netlyfly?style=flat-square&color=303036&label=release" alt="Последний релиз" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-303036?style=flat-square" alt="Windows 10 и 11, x64" />
  <img src="https://img.shields.io/badge/%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F-GPL--3.0-303036?style=flat-square" alt="Лицензия GPL-3.0" />
</p>

<p align="center">
  <a href="#about">О себе</a> ·
  <a href="#doing">Чем занимаюсь</a> ·
  <a href="#netlyfly">Netlyfly</a> ·
  <a href="#stack">Стек</a> ·
  <a href="#contact">Связаться</a>
</p>

---

<a id="about"></a>

## О себе

Привет, я **sezzynq**. Собираю небольшие проекты для Windows — в основном те, которыми пользуюсь сам. Начиналось всё с желания починить пару неудобств у себя на компьютере, а дальше появился **Netlyfly** и другие эксперименты.

Не студия и не команда — просто один человек, который делает нормальные инструменты и выкладывает их в открытый доступ.

<a id="doing"></a>

## Чем занимаюсь

| Направление | Что это значит |
| :--- | :--- |
| **Сеть и обходы блокировок** | Telegram, DPI, WARP. Сейчас живёт в Netlyfly — главном проекте. |
| **Оптимизация Windows** | Чистка системы, службы, параметры и настройки, чтобы ПК работал ровнее и тише. |
| **Утилиты и эксперименты** | Мелкие инструменты и идеи, которые появляются по ходу — от автоматизации до интерфейсов. |

<a id="netlyfly"></a>

## Главный проект — Netlyfly

<p align="center">
  <a href="https://github.com/sezzynqq/netlyfly">
    <img src="./assets/netlyfly.png" alt="Netlyfly — главный экран" width="100%" />
  </a>
</p>

**Netlyfly** — приложение для Windows, которое собирает три вещи, обычно живущие отдельно:

| Компонент | Что делает |
| :--- | :--- |
| **Telegram WS-прокси** | Поднимает локальный MTProto-прокси через WebSocket и сразу отдаёт готовую ссылку. |
| **Zapret / обход DPI** | Стратегии `winws` с WinDivert, автоподбор рабочей стратегии и проверка по сервисам. |
| **Cloudflare WARP** | Импорт WireGuard / AmneziaWG, раздельное туннелирование по адресам, программам и процессам. |

Интерфейс — монохромное стекло с акцентом `#6D5EF5`, русский / английский / украинский, трей, автозапуск и журнал событий.

<p align="center">
  <a href="https://github.com/sezzynqq/netlyfly/releases/latest"><img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D1%89%D0%B8%D0%BA-6D5EF5?style=for-the-badge&logo=windows&logoColor=white" alt="Скачать установщик" /></a>
  &nbsp;
  <a href="https://github.com/sezzynqq/netlyfly"><img src="https://img.shields.io/badge/%D0%98%D1%81%D1%85%D0%BE%D0%B4%D0%BD%D0%B8%D0%BA%D0%B8-GitHub-303036?style=for-the-badge&logo=github&logoColor=white" alt="Исходники на GitHub" /></a>
</p>

<a id="stack"></a>

## Стек

<p align="center">
  <img src="https://img.shields.io/badge/Electron-303036?style=for-the-badge&logo=electron&logoColor=9a9aab" alt="Electron" />
  <img src="https://img.shields.io/badge/React-303036?style=for-the-badge&logo=react&logoColor=9a9aab" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-303036?style=for-the-badge&logo=typescript&logoColor=9a9aab" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-303036?style=for-the-badge&logo=vite&logoColor=9a9aab" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind-303036?style=for-the-badge&logo=tailwindcss&logoColor=9a9aab" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer%20Motion-303036?style=for-the-badge&logo=framer&logoColor=9a9aab" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Supabase-303036?style=for-the-badge&logo=supabase&logoColor=9a9aab" alt="Supabase" />
  <img src="https://img.shields.io/badge/Windows-303036?style=for-the-badge&logo=windows&logoColor=9a9aab" alt="Windows" />
</p>

## Статистика

<p align="center">
  <a href="https://github.com/sezzynqq/netlyfly/stargazers"><img src="https://img.shields.io/github/stars/sezzynqq/netlyfly?style=flat-square&color=6D5EF5&label=stars" alt="Звёзды" /></a>
  <a href="https://github.com/sezzynqq/netlyfly/forks"><img src="https://img.shields.io/github/forks/sezzynqq/netlyfly?style=flat-square&color=303036&label=forks" alt="Форки" /></a>
  <a href="https://github.com/sezzynqq/netlyfly/releases"><img src="https://img.shields.io/github/downloads/sezzynqq/netlyfly/total?style=flat-square&color=6D5EF5&label=downloads" alt="Скачивания" /></a>
  <a href="https://github.com/sezzynqq/netlyfly/commits/main"><img src="https://img.shields.io/github/last-commit/sezzynqq/netlyfly?style=flat-square&color=303036&label=last%20commit" alt="Последний коммит" /></a>
  <a href="https://github.com/sezzynqq/netlyfly/issues"><img src="https://img.shields.io/github/issues/sezzynqq/netlyfly?style=flat-square&color=303036&label=open%20issues" alt="Открытые задачи" /></a>
</p>

<a id="contact"></a>

## Связаться

<p align="center">
  Открыт к вопросам, идеям и отчётам об ошибках — удобнее всего через issues в репозитории.
</p>

<p align="center">
  <a href="https://github.com/sezzynqq/netlyfly/issues"><img src="https://img.shields.io/badge/issues-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B8%D1%82%D1%8C%20%D0%BE%20%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC%D0%B5-6D5EF5?style=flat-square&logo=github&logoColor=white" alt="Сообщить о проблеме" /></a>
  <a href="https://github.com/sezzynqq"><img src="https://img.shields.io/badge/github-sezzynqq-303036?style=flat-square&logo=github&logoColor=9a9aab" alt="GitHub" /></a>
</p>

<p align="center">
  <sub>Windows 10/11 x64 · проекты, утилиты и настройка системы</sub>
</p>

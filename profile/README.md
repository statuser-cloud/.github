# Statuser (`statuser.cloud`)

Русский | [English](https://github.com/statuser-cloud/.github/blob/main/profile/README.en.md)

**[Statuser](https://statuser.cloud)** — российский сервис мониторинга сайтов, API и серверов со страницами статуса, уведомлениями в Telegram, MAX и рабочие чаты и проверкой реестра РКН.

## Что умеет Statuser

| Категория | Возможности |
| --- | --- |
| **Типы проверок** | HTTP/HTTPS, поиск ключевого слова, ICMP (ping), TCP-порт, DNS-записи, срок действия SSL и домена, проверка реестра РКН, Heartbeat для cron и бэкапов, браузерные сценарии Playwright, проверка LLM API |
| **Регионы проверок** | Москва (`msk-1`), Санкт-Петербург (`spb-1`), Алматы (`ala-1`), Амстердам (`ams-1`), Нью-Йорк (`nyc-1`) |
| **Уведомления** | Telegram, MAX, Email, Slack, Discord, Mattermost, Rocket.Chat, Пачка, вебхуки и голосовые звонки при сбоях |
| **Диагностика сбоев** | Скриншот страницы в момент падения, трассировка (`ping`, `mtr`, `traceroute`, `nmap`), видео и трейс сценария, разбор Statuser AI, экспорт в PDF |
| **Страницы статуса** | Публичные и приватные (доступ по паролю), свой домен, управление индексацией (`noindex`), плановые работы, отчёты об инцидентах, подписка по email, White Label |
| **Автоматизация** | Публичный [REST API](https://statuser.cloud/api-reference), официальный [CLI](https://github.com/statuser-cloud/cli) и [MCP-сервер](https://github.com/statuser-cloud/mcp) |
| **Тарифы** | Бесплатный тариф и платные планы — актуальные условия на [statuser.cloud/pricing](https://statuser.cloud/pricing) |

## Открытые репозитории

| Репозиторий | Зачем нужен | Установка / быстрый старт |
| --- | --- | --- |
| [statuser-cloud/mcp](https://github.com/statuser-cloud/mcp) | Официальный MCP-сервер для Claude Code, Cursor, VS Code, Windsurf и Claude Desktop | `https://mcp.statuser.cloud` или `npx -y @statuser/mcp` |
| [statuser-cloud/cli](https://github.com/statuser-cloud/cli) | Утилита командной строки: серверы и Playwright-сценарии как код, пауза в CI и heartbeat | `npm install -g @statuser/cli` или `brew install statuser-cloud/tap/statuser` |
| [statuser-cloud/examples](https://github.com/statuser-cloud/examples) | Готовые шаблоны: бэкапы PostgreSQL, MySQL и MS SQL с heartbeat, обёртка cron, systemd-таймеры и CI | `git clone https://github.com/statuser-cloud/examples.git` |
| [statuser-cloud/homebrew-tap](https://github.com/statuser-cloud/homebrew-tap) | Tap-репозиторий Homebrew для macOS и Linux | `brew install statuser-cloud/tap/statuser` |

## Ссылки

- Сайт и панель управления: [statuser.cloud](https://statuser.cloud)
- Документация: [statuser.cloud/docs](https://statuser.cloud/docs)
- Справочник API: [statuser.cloud/api-reference](https://statuser.cloud/api-reference)
- Описание для LLM-агентов: [statuser.cloud/llms.txt](https://statuser.cloud/llms.txt)
- Контакты: [info@statuser.cloud](mailto:info@statuser.cloud)

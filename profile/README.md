# Statuser (`statuser.cloud`)

[Русский](#statuser-ru) | [English](#statuser-en)

<a id="statuser-ru"></a>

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

---

<a id="statuser-en"></a>

# Statuser (`statuser.cloud`) — English

**[Statuser](https://statuser.cloud)** is an uptime monitoring platform for websites, APIs, servers, cron jobs, and public status pages.

## Capabilities Overview

| Area | Details |
| --- | --- |
| **Check types** | HTTP/HTTPS, keyword matching, ICMP ping, TCP port, DNS records, SSL & domain expiration, RKN blocklist check, Heartbeat (cron & DB backups), Playwright browser scenarios, LLM endpoint checks |
| **Probe locations** | Moscow (`msk-1`), Saint Petersburg (`spb-1`), Almaty (`ala-1`), Amsterdam (`ams-1`), New York (`nyc-1`) |
| **Notifications** | Telegram, MAX, Email, Slack, Discord, Mattermost, Rocket.Chat, Pachca, custom webhooks, voice calls |
| **Incident diagnostics** | Failure screenshots, network trace (`ping`, `mtr`, `traceroute`, `nmap`), Playwright traces & video, AI summaries, PDF reports |
| **Status pages** | Public & private (password-protected access), custom domains, search indexing control (`noindex`), planned maintenance, incident reports, email subscribers, White Label |
| **Automation** | Public [REST API](https://statuser.cloud/api-reference), [CLI](https://github.com/statuser-cloud/cli), and [MCP server](https://github.com/statuser-cloud/mcp) |
| **Plans** | Free tier and paid plans — see current limits and pricing at [statuser.cloud/pricing](https://statuser.cloud/pricing) |

## Open-Source Repositories

| Repository | Purpose | Quick start |
| --- | --- | --- |
| [statuser-cloud/mcp](https://github.com/statuser-cloud/mcp) | Official MCP server for Claude Code, Cursor, VS Code, Windsurf, and Claude Desktop | `https://mcp.statuser.cloud` or `npx -y @statuser/mcp` |
| [statuser-cloud/cli](https://github.com/statuser-cloud/cli) | Command-line interface: servers & Playwright scenarios as code, CI maintenance, heartbeat wrapper | `npm install -g @statuser/cli` or `brew install statuser-cloud/tap/statuser` |
| [statuser-cloud/examples](https://github.com/statuser-cloud/examples) | Ready-to-use PostgreSQL, MySQL, and MS SQL backup scripts with heartbeat, cron wrapper, systemd timers, and CI workflows | `git clone https://github.com/statuser-cloud/examples.git` |
| [statuser-cloud/homebrew-tap](https://github.com/statuser-cloud/homebrew-tap) | Homebrew tap for macOS and Linux | `brew install statuser-cloud/tap/statuser` |

## Links

- Website: [statuser.cloud](https://statuser.cloud)
- Documentation: [statuser.cloud/docs](https://statuser.cloud/docs)
- OpenAPI reference: [statuser.cloud/api-reference](https://statuser.cloud/api-reference)
- LLM summary: [statuser.cloud/llms.txt](https://statuser.cloud/llms.txt)
- Contact: [info@statuser.cloud](mailto:info@statuser.cloud)

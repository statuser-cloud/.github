# Statuser (`statuser.cloud`)

[Русский](https://github.com/statuser-cloud) | English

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

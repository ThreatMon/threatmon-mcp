# ThreatMon MCP Server

<img src="assets/threatmon-icon-1024.png" alt="ThreatMon" width="96" align="right">

Connect Claude, ChatGPT, Cursor, VS Code, Gemini CLI and other MCP clients to your
[ThreatMon](https://threatmon.io) data and ask questions in plain language: open alarms,
attack surface, vulnerabilities, dark web and ransomware exposure, brand abuse, takedowns
and threat intelligence.

| | |
|---|---|
| **Server address** | `https://mcp.threatmonit.io/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.0 (sign in with your ThreatMon access key) |

- **Read-only.** Nothing is created, changed or deleted.
- **Your company only.** Every request is limited to your own company.
- **Results not stored.** ThreatMon does not store the results. Your AI app receives them
  under your own agreement with that provider.

## Before you start

You need a ThreatMon licence and your **access key**. In the ThreatMon platform, open
**Settings → Integrations → MCP**. The page shows the server address and your access key
(it starts with `tmk_`).

Treat the access key like a password. Anyone who has it can read your ThreatMon data
through an AI assistant.

## Connect your AI app

In every client the flow is the same: add the server address, click **Connect**, and on the
ThreatMon page that opens check the name of the app, paste your access key and click
**Authorize**.

### Claude (claude.ai, Claude Desktop)

1. Open **Settings → Connectors** and choose **Add custom connector**.
2. Enter `ThreatMon` as the name and `https://mcp.threatmonit.io/mcp` as the URL.
3. Click **Connect**, paste your access key on the ThreatMon page and click **Authorize**.
4. In a chat, enable the ThreatMon connector from the tools menu and ask a question.

On Team and Enterprise plans an owner adds the connector once for the organisation. Each
person then connects with the access key.

### Claude Code

```bash
claude mcp add --transport http threatmon https://mcp.threatmonit.io/mcp
```

Then run `/mcp` in Claude Code, choose **threatmon** and sign in.

### ChatGPT

Find **ThreatMon** in the ChatGPT app directory and click **Connect**, or add a custom
connector with the server address `https://mcp.threatmonit.io/mcp` and sign in with your
access key. The ChatGPT tab on the ThreatMon MCP page shows the current menu path.

### Cursor

Install **ThreatMon** from the Cursor Marketplace, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "threatmon": { "url": "https://mcp.threatmonit.io/mcp" }
  }
}
```

### VS Code

Run **MCP: Add Server**, choose **HTTP**, and enter `https://mcp.threatmonit.io/mcp`.
Or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "threatmon": { "type": "http", "url": "https://mcp.threatmonit.io/mcp" }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/ThreatMon/threatmon-mcp
```

### Other clients

Any MCP client that supports Streamable HTTP and OAuth 2.0 can connect with the server
address above. Menu names change often. If a path differs, look for Connectors, Apps or
MCP Servers.

## Things to ask

- Which critical or high alarms are open right now? Group them by category.
- List the vulnerabilities on our main domains and tell me which to fix first.
- Are there dark web posts or ransomware victims that mention our company or industry?
- Which of our SSL certificates expire in the next 30 days?
- Explain CVE-2024-3400 and tell me whether it matters for our attack surface.
- Show brand-abuse detections (fake accounts, leaked code) from the last two weeks.

## Available tools

All tools are read-only. Which tools you see depends on the modules in your contract.

### Platform tools

| Area | Tools |
|---|---|
| Attack Surface | `get_company_maindomains`, `get_digital_assets`, `get_digital_asset_statistics`, `get_company_openports`, `get_openports_statistics`, `get_ssl_expire_info`, `get_domain_vulnerabilities`, `get_subdomain_vulnerabilities` |
| Dark Web and Ransomware | `get_darkweb_news`, `get_darkweb_statistics`, `get_ransomware_feed`, `get_ransomware_stats` |
| Alarms | `search_alarms`, `alarm_statistic`, `get_alarm_types` |
| Threat Intelligence | `check_ioc`, `search_iocs`, `get_cve_info` |
| Company | `get_ciso_dashboard`, `get_company_vip_employees`, `get_overall_compliance_overview` |

### Operation tools

| Area | What it covers |
|---|---|
| Brand Abuse | Detections that misuse your brand on social media, developer platforms, ads and other monitored sources. |
| Takedown | Takedowns and data removals made for your company, with their status and history. |
| Alarm Detail | The full record behind a single alarm, such as its content, details and history. |
| Alarm Counts | Alarm totals for your company, grouped by fields such as severity, title and type. |
| Contract | What your contract includes and how much of each limit is in use. |
| Attack Surface Incidents | Incidents found on your attack surface, such as exposures and misconfigurations, with their statistics. |
| Intelligence | Broader threat intelligence, such as CVE analysis, indicators of compromise and security news. |

## Troubleshooting

| What you see | What to do |
|---|---|
| `401 Unauthorized`, or the sign-in page says the key is not valid | Copy the key again from the MCP page. A new licence or a renewal can take up to a day to become active. If it still fails, contact support. |
| "Too many attempts" on the sign-in page | Wait a few minutes and start the connection again from your AI app. |
| A tool answers "could not complete this request" | Try again shortly. If it continues, contact support with the time of the call. |
| Many calls fail in a row | The server allows about 5 requests per second per key. Slow the workflow down. |
| A tool returns an empty result | The module may not be part of your contract, or there is nothing to report for your company yet. |
| Brand abuse or takedown tools are missing | Contact support. |
| The tool list is out of date after an update | Disconnect and reconnect the connector. |
| The access key has leaked | Tell ThreatMon support. Every sign-in made with the key stops working immediately. |

## Privacy and terms

- [Privacy Policy](https://threatmon.io/privacy-policy/)
- [Platform Terms of Use](https://threatmon.io/platform-terms-of-use/)

## Support

[threatmon.io/contact-us](https://threatmon.io/contact-us/)

## About this repository

This repository holds the public listing files for the hosted ThreatMon MCP Server
(Cursor plugin, Gemini CLI extension and MCP Registry metadata). The server itself is
hosted by ThreatMon at the address above; there is nothing to build or run locally.

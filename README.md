# Unhidea Research & Market Intelligence MCP Server (v2.0)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.lijiumixin%2Funhidea--research--mcp-6366f1.svg)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.lijiumixin%2Funhidea-research-mcp/versions/latest)
[![Unhidea Wall Street Research MCP connector](https://glama.ai/mcp/connectors/io.github.lijiumixin/unhidea-research-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.lijiumixin/unhidea-research-mcp)
[![Unhidea Research MCP Server on AI Agents Listing](https://aiagentslisting.com/unhidea-research-mcp-server/badge.svg?claim=d7632f86cdd60455ccd08e6c266d154c)](https://aiagentslisting.com/mcp/unhidea-research-mcp-server)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-111827.svg)](https://unhidea.com/en/mcp)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.0%20%2B%20Bearer-2563eb.svg)](https://unhidea.com/en/mcp)
[![Scope](https://img.shields.io/badge/Scope-Read--Only-0f766e.svg)](#authentication--permissions)
[![Tools](https://img.shields.io/badge/Tools-11-16a34a.svg)](#available-tools-11-read-only)
[![Prompts](https://img.shields.io/badge/Prompts-8-7c3aed.svg)](#built-in-workflow-prompts-8)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Strictly read-only remote Streamable HTTP & OAuth 2.0 Model Context Protocol (MCP) server (v2.0.0) providing 11 consolidated tools and 8 built-in workflow prompts across Unhidea’s published institutional research commentary, multi-bank briefings, live market intelligence feeds, and member website favorites in 11 languages.**

- **Official MCP Registry ID:** `io.github.lijiumixin/unhidea-research-mcp` (`v2.0.0`)
- **Remote Endpoint:** `https://mcp.unhidea.com/mcp`
- **Transport:** Streamable HTTP (protocol `2025-03-26`)
- **Server Card:** `https://mcp.unhidea.com/.well-known/mcp/server-card.json`
- **Agent Setup Guide:** `https://mcp.unhidea.com/install.md`
- **Authentication:** OAuth 2.0 Dynamic Client Registration with PKCE (`S256`) or Personal Bearer Key (`Authorization: Bearer <key>`)
- **Permissions / Scope:** Strictly read-only (`research:read`; OAuth authorization server also supports `offline_access` for refresh tokens). No write scopes, no write mutations, and no trade execution.
- **Membership Access:** Active Unhidea membership required to authorize and call tools ([Pricing](https://unhidea.com/en/pricing))
- **Documentation & Key Setup:** https://unhidea.com/en/mcp (中文说明：https://unhidea.com/zh-hans/mcp)
- **Public Web Hubs:** [Research Library](https://unhidea.com/en/library) · [Companies](https://unhidea.com/en/companies) · [Institutions](https://unhidea.com/en/institutions) · [Street Daily](https://unhidea.com/en/street-daily) · [Market Flash](https://unhidea.com/en/flash) · [Calendar](https://unhidea.com/en/calendar) · [US Options Risk](https://unhidea.com/en/options-stress)
- **Companion Open Dataset (MIT):** [wall-street-research-entities](https://github.com/lijiumixin/wall-street-research-entities)
- **Updates on X:** https://x.com/Unhidea

---

## Service Scope & Boundaries

- **What this MCP server provides:** Strictly read-only structured text-indexing and retrieval over Unhidea’s published editorial commentary (research breakdowns, multi-bank daily/weekly briefings, topic briefs, daily market briefs, and curated interviews), live public market intelligence feeds (Market Flash & 27 curated Wall Street Voices, global Macro & US Earnings Calendar, U.S. Congress trade disclosures, US Options Risk / SPX Stress, and Fed Hawk–Dove Index), and the signed-in member’s saved website favorites across 11 languages.
- **What it does NOT do:** This MCP server does **not** distribute third-party institutional PDF files, does **not** accept write actions (legacy v1 write tools such as `set_watchlist` and `submit_topic_request`, along with the `research:write` scope, were removed in v2.0), does **not** generate images/video/audio, and does **not** provide brokerage connectivity or automated trade execution.
- **Informational reference only:** All articles, market indicators, and MCP tool outputs are provided strictly for informational reading and research reference and do not constitute financial, investment, tax, or legal advice.
- **Policies:** [Terms of Service](https://unhidea.com/en/terms/) · [Privacy Policy](https://unhidea.com/en/privacy/) · [Refund Policy](https://unhidea.com/en/refund/)

---

## Authentication & Permissions

### Option 1: OAuth 2.0 (Preferred — Clients Supporting Dynamic Client Registration)

Add the remote server URL directly in your MCP client (e.g. Claude, Claude Code, Codex CLI, ChatGPT, or OAuth-capable hosts):

```text
https://mcp.unhidea.com/mcp
```

- **Protected Resource Metadata:** `https://mcp.unhidea.com/.well-known/oauth-protected-resource/mcp`
- **Authorization Server Metadata:** `https://unhidea.com/.well-known/oauth-authorization-server`
- **Resource Scope:** `research:read` (read-only access across all 11 tools and 8 prompts; `offline_access` is supported by the authorization server for refresh tokens).

### Option 2: Personal Bearer Key (Fallback — Cursor, Windsurf, Custom Agents)

1. Sign in with an active Unhidea membership and generate a personal MCP key at https://unhidea.com/en/mcp (or https://unhidea.com/zh-hans/mcp).
2. Add the server to your `mcp_config.json` / `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "unhidea": {
      "url": "https://mcp.unhidea.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_UNHIDEA_MCP_KEY>"
      }
    }
  }
}
```

For Claude Code / Codex CLI / VS Code one-line setup instructions, see `https://mcp.unhidea.com/install.md`.

---

## Available Tools (11, Read-Only)

All 11 tools declare `readOnlyHint: true`, `destructiveHint: false`, and `idempotentHint: true`:

| Tool | Layer | Purpose |
| --- | --- | --- |
| `search` | Research | Search published Unhidea institutional research commentary by keyword, company/ticker, institution, topic, report category (`content_type`), depth (`min_pages`), editorial signal (`signal_tone`), review score (`min_score`), or date. |
| `fetch` | Research | Retrieve structured public summary, takeaway, section commentary, figure captions, tags, and canonical URL for any Unhidea article ID or semantic slug across 6 channels (`research`, `bank_daily`, `bank_weekly`, `topic_brief`, `brief`, `interview`) in any of 11 languages. Does not return third-party PDF files. |
| `company_brief` | Research | Unified company dossier combining cross-institution research comparison, sourced rating/target-price/EPS/revenue/CapEx/FCF metric history and later-disclosure comparisons, plus live Market Flash alerts, upcoming US Earnings, and recent U.S. Congress trades. |
| `research_analysis` | Research | Run 4 deep analytical modes over published research: `coverage_map` (topic/company/institution landscape & reading shortlist), `event_clusters` (multi-bank same-event reports), `evidence` (supporting vs. counter passages & caveats), and `replay` (point-in-time historical snapshot). |
| `briefings` | Briefings | Read editorial briefings across 11 languages: daily multi-bank synthesis (`bank_daily`), weekly recap (`bank_weekly`), thematic stage deep dives (`topic_brief`), market briefs (`brief`), and curated interviews (`interview`). |
| `market_pulse` | Live Market | One-call executive market radar aggregating latest Street Daily/Weekly, hot Topic Briefs, breaking Market Flash, latest Wall Street Voices quotes, upcoming Macro & US Earnings, recent U.S. Congress trades, US Options Risk / SPX Stress score, and Fed Hawk–Dove Index. |
| `market_flash` | Live Market | Query real-time US equities & global macro breaking news wire plus 27 curated Wall Street Voices (`voice_group`: `fed`, `econ`, `trader`, `strat`) with importance (1–5), sentiment, session tag, tickers, and pre-linked Unhidea research. |
| `market_calendar` | Live Market | Query global macroeconomic releases (scheduled time, actual, consensus, previous, surprise) and US earnings calendar (date, BMO/AMC session, market-cap tier, fiscal quarter, Unhidea company hub link). |
| `congress_trades` | Live Market | Query disclosed U.S. House & Senate stock trades, bipartisan consensus holdings (`bipartisan`), most active politicians, top traded issuers, and overview statistics. |
| `market_indicators` | Live Market | Get quantitative market regime gauges: US Options Risk / SPX Stress (0–100 score, stage 1–4, VIX/VVIX/SKEW/Put-Call/GEX/Dealer Gamma/DIX/NDF) and Fed Hawk–Dove Index (−10 to +10, dispersion, FOMC delta, next meeting). |
| `my_favorites` | Personal | Read the signed-in member’s saved favorite articles from the Unhidea website, including titles, summaries, signal badges, and canonical URLs. |

---

## Built-In Workflow Prompts (8)

| Prompt | Purpose |
| --- | --- |
| `daily_market_briefing` | Build an executive daily market & institutional briefing from `market_pulse`, `briefings(bank_daily)`, and `market_calendar`. |
| `company_360_dossier` | Compile a 360-degree company dossier combining `company_brief`, `research_analysis(evidence)`, and `fetch`. |
| `topic_deep_dive` | Synthesize multi-bank consensus, stage evolution, covered companies, and key debates via `briefings(topic_brief)`, `research_analysis(coverage_map)`, and `search`. |
| `earnings_playbook` | Prepare a pre-earnings setup or post-earnings review combining `market_calendar(earnings)`, `company_brief`, `research_analysis(event_clusters)`, and `market_flash`. |
| `macro_risk_check` | Run a macro and options regime risk check combining `market_indicators(all)`, `market_calendar(macro)`, `market_flash`, and `search`. |
| `bull_vs_bear_debate` | Stress-test an investment thesis by contrasting supporting institutional evidence against cautious/shift signals and caveats. |
| `congress_signal_scan` | Cross-check recent U.S. Congress stock trades and bipartisan holdings against institutional research and upcoming earnings windows. |
| `favorites_digest` | Synthesize the member’s saved Unhidea website favorites (`my_favorites`) into a structured review note checked against today’s `market_pulse`. |

---

## Example Prompts

- *"Run `company_brief` for NVIDIA and summarize where Goldman Sachs, Morgan Stanley, J.P. Morgan, and Citi disagree on FY27 gross margin and CapEx."*
- *"Use `research_analysis` with `mode: "evidence"` on Apple (`query: gross margin memory costs`, `counter_query: Services revenue acceleration`)."*
- *"Call `market_pulse` for a 1-minute pre-market overview covering Street Daily, priority Flash, US Earnings, SPX Options Risk, and Fed Hawk–Dove stance."*
- *"Use `congress_trades` (`view: "bipartisan"`) and cross-check the top tickers against `company_brief`."*

---

## Support & License

- Website: https://unhidea.com/en/
- Support: help@unhidea.com
- X: https://x.com/Unhidea
- Documentation & manifest license: [MIT](LICENSE)

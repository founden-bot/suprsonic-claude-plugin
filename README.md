# Suprsonic for Claude Code

Give Claude Code live data from the web and media tools through [Suprsonic](https://suprsonic.ai/integrations/claude-code?utm_source=claude-plugin&utm_medium=readme)'s hosted MCP server on one 12-month valid API key or one-click OAuth sign-in: Google results, pages read as Markdown, screenshots, researched reports, company details, work emails found and verified, phone checks, tech stack and WHOIS, transcripts, speech and images.

The plugin adds:

- **The Suprsonic hosted MCP server** (`https://suprsonic.ai/v1/mcp`, 26 tools over Streamable HTTP with native OAuth sign-in).
- **A skill** (`skills/suprsonic`) that guides Claude Code on which tool fits which job, starts with the cheapest option, and handles credit errors cleanly.

## Install in Claude Code

Add this marketplace and install the plugin inside Claude Code:

```text
/plugin marketplace add founden-bot/suprsonic-claude-plugin
/plugin install suprsonic@suprsonic
```

Or add the hosted MCP server directly from your shell (Claude Code signs in via OAuth on first call, or pass a key header):

```bash
claude mcp add --transport http suprsonic https://suprsonic.ai/v1/mcp
```

With an explicit API key from [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key?utm_source=claude-plugin&utm_medium=readme) (25 free credits once your email is confirmed, no card needed):

```bash
claude mcp add --transport http suprsonic https://suprsonic.ai/v1/mcp \
  --header "Authorization: Bearer $SUPRSONIC_API_KEY"
```

## Tools (26 capabilities)

| Tool | What it does |
|---|---|
| `search` | Google results (web, News, Scholar, Shopping, Maps places and reviews), or a written answer with citations |
| `scrape` | Any page as Markdown or HTML, JavaScript-rendered and bot-protected pages included |
| `screenshot` | A rendered screenshot of a page |
| `research` | Multi-step research into a report with its sources |
| `companies` | A company's details from its domain |
| `emails`, `email-verify` | Find a work email, check whether an address takes mail |
| `profiles`, `phones`, `phone-verify` | Professional profiles, direct numbers, phone checks |
| `site-intel` | WHOIS, DNS, SSL, tech stack, email security and subdomains of a domain |
| `transcribe`, `stt`, `subtitle` | Transcripts with speakers and timestamps (audio, video, YouTube), SRT or VTT |
| `tts`, `sound-generate` | Speech from text, sound effects |
| `images`, `bg-remove` | Images from a prompt, backgrounds removed |
| `documents`, `invoice-parse`, `file-convert` | Structured data from pages and documents, file conversion |
| `code-execute` | Code run in a sandbox |
| `video-info`, `video-download` | A video's details and a download link |
| `domains` | Domain name ideas checked for availability |
| `sms` | SMS or WhatsApp messages (the skill asks for confirmation before sending) |

Full tool list and prices: [suprsonic.ai/llms.txt](https://suprsonic.ai/llms.txt).

## What it costs

A call is charged only when it succeeds, from credits you buy once: no subscription, and they are valid for 12 months. After the 25 free credits:

- [Starter Pack, $9](https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=claude-plugin&utm_medium=readme): 500 credits valid for 12 months.
- [Starter Balance, $25](https://suprsonic.ai/get-api-key?buy_pack=balance_25&utm_source=claude-plugin&utm_medium=readme): pay-per-1,000 volume pricing (e.g. $3/1k web search, $6/1k email verification).
- [Pro Pack, $99](https://suprsonic.ai/get-api-key?buy_pack=pro_99&utm_source=claude-plugin&utm_medium=readme): 9,000 credits.
- [Growth Pack, $250](https://suprsonic.ai/get-api-key?buy_pack=volume_250&utm_source=claude-plugin&utm_medium=readme): 23,000 credits.
- Or a prepaid dollar balance that pays each call at its per-1,000 price ([$100](https://suprsonic.ai/get-api-key?buy_pack=balance_100&utm_source=claude-plugin&utm_medium=readme), [$250](https://suprsonic.ai/get-api-key?buy_pack=balance_250&utm_source=claude-plugin&utm_medium=readme), [$500](https://suprsonic.ai/get-api-key?buy_pack=balance_500&utm_source=claude-plugin&utm_medium=readme)).

Every pack and price: [suprsonic.ai/plans](https://suprsonic.ai/plans?utm_source=claude-plugin&utm_medium=readme). Prefer zero signup and zero API keys? Call all 26 capabilities per request over HTTP 402 (x402 USDC on Base and Stripe MPP) at [suprsonic.ai/pay-per-call](https://suprsonic.ai/pay-per-call).

## Support

Email [support@suprsonic.ai](mailto:support@suprsonic.ai) or open an issue in this repository.

## License

MIT

### Official Integrations & Agent Protocols
- **Official n8n Verified Community Node** (approved for n8n Cloud and self-hosted): search **Suprsonic** (`n8n-nodes-suprsonic`) in n8n or download ready-to-import workflow JSON blueprints at [suprsonic.ai/integrations/n8n](https://suprsonic.ai/integrations/n8n).
- **Official Make.com App** (approved and live across all Make zones): search **Suprsonic** in Make's scenario builder ([setup guide](https://suprsonic.ai/integrations/make)).
- **Remote MCP Server**: `https://suprsonic.ai/v1/mcp` (OAuth 2.1 / API key; Official MCP Registry: `ai.suprsonic/mcp`).
- **Keyless x402 / MPP MCP Server**: `POST https://suprsonic.ai/api/pay/mcp` (no signup or API key; `initialize` & `tools/list` free, unpaid `tools/call` returns HTTP 402 Base USDC / Tempo USDC.e).
- **A2A v0.3 Agent Endpoint**: `https://suprsonic.ai/a2a` (`/.well-known/agent-card.json`, verified on A2A Registry & Agentry).
- **26 Keyless HTTP 402 Endpoints**: `$0.01-$0.09/call` via x402 (Base USDC) and Stripe MPP ([catalog](https://suprsonic.ai/pay-per-call) | [x402 v2 Bazaar](https://suprsonic.ai/discovery/resources)).

## December 2026 Developer Guides & Benchmarks

- [Best Unified APIs for AI Agents in 2026 (One Key)](https://suprsonic.ai/articles/best-unified-apis-for-ai-agents-in-2026-one-key)
- [How to Download YouTube, TikTok, Instagram & Facebook Videos with an API (2026)](https://suprsonic.ai/articles/how-to-download-youtube-tiktok-facebook-videos-api-2026)
- [How to Scrape JavaScript & Anti-Bot Websites to Markdown with an API (2026)](https://suprsonic.ai/articles/how-to-scrape-javascript-websites-to-markdown-api-2026)
- [How to Verify Emails in Real Time & Bulk with a Pay-As-You-Go API (2026)](https://suprsonic.ai/articles/how-to-verify-emails-with-pay-as-you-go-api-2026)
- [How to Screenshot Anti-Bot Protected Websites with an API (2026)](https://suprsonic.ai/articles/how-to-screenshot-anti-bot-protected-websites-api-2026)
- [How to Search Google SERPs, News & Maps Places with a Pay-As-You-Go API (2026)](https://suprsonic.ai/articles/how-to-search-google-serps-and-maps-with-api-2026)

## Live Browser Tools, 17 Agent Skills & Workflow Templates (Suprsonic)

Test every capability interactively in the browser or drop straight into Claude Code, Cursor, n8n, Make.com, or keyless x402 / Stripe MPP:

- **All 28 Unified APIs & Free API Key (25 credits, no card):** [suprsonic.ai/apis](https://suprsonic.ai/apis) · [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key)
- **Live Browser Tools (CSV/JSON export, $0 on failures):** [Deep Research](https://suprsonic.ai/deep-research) · [Structured JSON Extractor](https://suprsonic.ai/json-extractor) · [File Converter (17 formats)](https://suprsonic.ai/file-converter) · [People Enrichment](https://suprsonic.ai/people-enrichment) · [Company Enrichment](https://suprsonic.ai/company-enrichment) · [Google Maps Scraper](https://suprsonic.ai/google-maps-scraper) · [Invoice OCR](https://suprsonic.ai/invoice-parser) · [Background Remover](https://suprsonic.ai/background-remover) · [Text to Speech](https://suprsonic.ai/text-to-speech) · [AI Image Generator](https://suprsonic.ai/ai-image-generator) · [Sound Effects](https://suprsonic.ai/sound-effects-generator) · [Domain Checker](https://suprsonic.ai/domain-checker)
- **17 Ready-to-Use Agent Skills (Claude Code / Cursor / Codex):** [github.com/founden-bot/suprsonic-skills](https://github.com/founden-bot/suprsonic-skills)
- **12 Importable n8n Workflow Templates & Verified Node (`n8n-nodes-suprsonic`):** [github.com/founden-bot/n8n-suprsonic-workflows](https://github.com/founden-bot/n8n-suprsonic-workflows) · [suprsonic.ai/integrations/n8n](https://suprsonic.ai/integrations/n8n)
- **20+ Interactive Hugging Face Spaces:** [huggingface.co/suprsonic](https://huggingface.co/suprsonic)

## Q1 2027 Live Production Benchmark (Search, Scrape, Enrichment, Speech, Image)

Measured across 100,000+ live production calls (`2026-12-02` to `2027-01-01 UTC`, verifiable live via `curl -s https://suprsonic.ai/api/v1/reliability`; `5,257` failed calls in the last 7 days billed **`$0` / 0 credits**):

| Capability | Endpoint | 30-Day Success | p50 Latency | Credits / Call | Volume Balance Rate |
|---|---|---:|---:|---:|---|
| Google SERP Search | `POST /v1/search` (`serp`) | 99.9% | 1,236 ms | 1 | $3 / 1,000 calls |
| Web Scrape (Markdown) | `POST /v1/scrape` (`fast` / `standard`) | 86.5% / 85.2% | 1,975 ms / 2,047 ms | 1 / 2 | $1 / 1k or $5 / 1k |
| Company Enrichment | `POST /v1/companies/find` | 98.8% | 6,354 ms | 2 | $10 / 1,000 calls |
| Speech (TTS / STT) | `POST /v1/speech/synthesize` / `transcribe` | 97.4% / 96.9% | 3,179 ms / 606 ms | 2 | Credit packs / plans |
| AI Image Generation | `POST /v1/images/generate` | 100.0% | 8,004 ms | 1 to 5 | Credit packs / plans |

- **Copy-paste 5-API starter pipeline (Python & TypeScript):** [suprsonic-mcp-cookbook/starters/q1-2027-five-api-pipeline](https://github.com/founden-bot/suprsonic-mcp-cookbook/tree/main/starters/q1-2027-five-api-pipeline)
- **Zero-login live playground:** [suprsonic.ai/playground](https://suprsonic.ai/playground)
- **1-Click OAuth MCP Install:** [Install in Cursor](https://suprsonic.ai/mcp?client=cursor) | [Install in VS Code](https://suprsonic.ai/mcp?client=vscode) | [Claude Code & Codex](https://suprsonic.ai/mcp)
- **Funding & Auto-Top-Up:** 25 free credits on [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key), prepaid Stripe packs from $9 (valid 12 months, optional Auto-Top-Up at 50 credits) on [suprsonic.ai/plans](https://suprsonic.ai/plans), or [Start 7-day Pro Trial ($0 today, 300 credits)](https://suprsonic.ai/app/subscription?plan=pro&sent_by=playground&screen_hint=signup). CLI refill: `npx suprsonic credits` / `suprsonic credits`.

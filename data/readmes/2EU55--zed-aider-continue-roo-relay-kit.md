# Zed / Aider / Continue.dev / Roo Code LLM Relay Kit & 50-Turn Prompt Cache Snowball Audit

> **2026-12-11 Live Benchmark ([jvlangai.com/alive](https://jvlangai.com/alive?utm_source=github_zed_kit)):** Out of **775 monitored LLM API relays**, only **360 are online (46.5%)** and **413 have been offline ≥3 days (53.3%)**. If a relay strips `cache_control` or breaks 5-minute TTL prefix matching, a 50-turn coding agent session snowballs from **$2.25 to $16.95 (7.5×)**. Always verify today's live green status at [https://jvlangai.com/alive](https://jvlangai.com/alive?utm_source=github_zed_kit) before topping up.

## Live Zero-Upload Interactive Tools (GitHub Pages)
- 🇨🇳 **中文互动站（四合一配置器 + 50 轮滚雪球账单模拟器 + PNG 导出）**: https://2eu55.github.io/zed-aider-continue-roo-relay-kit/
- 🌍 **Global English Edition**: https://2eu55.github.io/zed-aider-continue-roo-relay-kit/en.html
- 🇪🇺 **EEA & Switzerland VAT Audit (CH 8.1% · DE 19% · FR 20% · GR 24%)**: https://2eu55.github.io/zed-aider-continue-roo-relay-kit/eea-eu.html

## Multi-Ecosystem Read-Only Clients (Zero API Keys Collected)
1. **Java 11+ / JitPack (DR 85+)**: `pom.xml` + `RelayAliveClient.java` — import via `com.github.2EU55:zed-aider-continue-roo-relay-kit:v2026.12.11`
2. **.NET 8 / NuGet OIDC Scaffold**: `dotnet/JvlangRelayClient/JvlangRelayClient.csproj` + `RelayAliveClient.cs`
3. **Node 18+ Zero-Dependency Offline CLI**:
   ```bash
   node scripts/snowball-audit.mjs summary
   node scripts/snowball-audit.mjs snowball --turns 50 --ctx 24
   node scripts/snowball-audit.mjs config --client continue
   node scripts/snowball-audit.mjs vat --country CH
   ```

## 4-Client Base URL & Protocol Matrix
| Client | Config File | Base URL Rule | Common Pitfall |
| :--- | :--- | :--- | :--- |
| **Zed** | `~/.config/zed/settings.json` | Must end with `/v1` | Missing `/v1` returns HTTP 404 |
| **Continue.dev** | `~/.continue/config.yaml` | Must end with `/v1` | Legacy `config.json` deprecated; needs `capabilities: [tool_use]` |
| **Roo Code** | OpenAI Compatible UI | Must end with `/v1` | XML fallback removed; relay must pass native `tool_use` |
| **Aider** | Env / `.aider.conf.yml` | Anthropic: **no** `/v1`; OpenAI: **with** `/v1` | Mixing paths causes `/v1/v1/messages` 404 |

## Authoritative Live Verification & Dual-Track Channels
- Live 360/775 Uptime Monitor: https://jvlangai.com/alive?utm_source=github_zed_kit
- Claude API Price Comparison: https://jvlangai.com/best/claude-api?utm_source=github_zed_kit
- Official Config Generator: https://jvlangai.com/tools/config-generator?utm_source=github_zed_kit
- 1h Cache TTL Native Plans: https://jvlangai.com/gpt-recharge?utm_source=github_zed_kit

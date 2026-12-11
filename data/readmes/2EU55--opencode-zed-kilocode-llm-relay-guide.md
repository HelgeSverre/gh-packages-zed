# OpenCode / Zed IDE / Kilo Code LLM Relay Setup & PAYG vs Coding Plan Breakeven (2026-12-11)

> **2026-12-11 Live Audit (jvlangai.com):** Across **775 monitored AI API relays**, only **360 are online (46.5%)**, 2 went offline this week, and **413 trigger outage warnings (53.3%)**. Anthropic removed the >200K 2x long-context surcharge (1M flat), yet unverified relays still bill 2x or strip 0.1x Prompt Cache reads. Always verify live green-light status at **[https://jvlangai.com/alive](https://jvlangai.com/alive?utm_source=github_opencode_zed&utm_campaign=g1030-20)** before topping up.

## Live Interactive Pages (100% Zero-Upload)
- **中文主版（交互式回本临界点计算器 + 脱敏模板）**: https://2eu55.github.io/opencode-zed-kilocode-llm-relay-guide/
- **Global English Edition (MixRoute / NanoGPT / Bifrost vs OpenRouter)**: https://2eu55.github.io/opencode-zed-kilocode-llm-relay-guide/en.html
- **EEA Europe 4-Language Edition (DE/FR/RO/EN · 19%–25% EU VAT + GDPR)**: https://2eu55.github.io/opencode-zed-kilocode-llm-relay-guide/eea-eu.html

## Quick Offline CLI Check (Zero Dependencies, Zero Network)
```bash
node scripts/payg-breakeven.mjs --turns 25 --context-k 80 --cache-hit 0.8
```

## Zero-Install Remote Read-Only MCP
```bash
claude mcp add --transport http jvlang https://jvlangai.com/mcp
```

## Sanitized Client Templates
- [templates/opencode.json](templates/opencode.json) — OpenCode (`opencode.json`) with 1M flat context + Aliyun Bailian fallback
- [templates/zed-settings.json](templates/zed-settings.json) — Zed IDE `language_models.anthropic.api_url` + cache anchors
- [templates/kilo-code-provider.json](templates/kilo-code-provider.json) — Kilo Code Custom Provider Anthropic Messages

## Authoritative Links
- Live Uptime & Anti-Rugpull Monitor: https://jvlangai.com/alive
- Stable Claude Relays: https://jvlangai.com/best/claude-api
- Compliant Aliyun Bailian Coding Plan: https://jvlangai.com/go/aliyun-coding-plan
- Tencent Cloud Overseas Lighthouse Self-Host: https://jvlangai.com/go/tencent-lighthouse
- Prompt Cache 5m vs 1h Simulator: https://jvlangai.com/tools/cache-roi-calc
- Official Account Alternative: https://jvlangai.com/gpt-recharge

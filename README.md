# Verified AI Model Pricing, Caching & Retirement Catalog

Machine-readable, source-verified **API list prices, prompt-caching rates, context limits, vision/tool flags, scheduled price changes, and provider retirement dates** across major AI providers.

Every entry is checked directly against the provider's official pricing or deprecation documentation — no scraped guesses, no unverified cached prices.

- **Catalog version:** `2026-11-22` (exported `2026-12-01`)
- **Files:** [`models.json`](models.json) · [`models.csv`](models.csv) · [`retirements.json`](retirements.json)
- **License:** MIT

> Maintained from the live catalog of **[MinTK](https://mintk.io/)** — a self-hosted, single-binary Go AI gateway that warns callers before models retire (`X-MinTK-Model-Warning`), cuts wasted JSON/tool tokens losslessly, and reconciles exact provider-reported tokens against cloud bills.
> Want to see how many tokens your JSON tool payloads waste? Try the 100% client-side **[AI Token Waste Calculator](https://mintk.io/waste.html)** (zero network calls).

---

## Active Models (USD per 1M tokens)

| Provider | Model | Context | Input | Output | Cached Input | Capabilities | Retires | Verified | Source |
|---|---|---:|---:|---:|---:|---|---|---|---|
| openai | `gpt-6.2-astra` | 1.05M | $8.00 | $40.00 | $0.40 | text, vision, tools | — | 2026-11-21 | [source](https://developers.openai.com/api/docs/models) |
| openai | `gpt-6.2-sol` | 1.05M | $2.00 | $10.00 | $0.10 | text, vision, tools | — | 2026-11-21 | [source](https://developers.openai.com/api/docs/models) |
| openai | `gpt-6.1-terra` | 1.05M | $1.00 | $5.00 | — | text, vision, tools | — | 2026-10-19 | [source](https://developers.openai.com/api/docs/models) |
| openai | `gpt-6-astra` | 1.05M | $10.00 | $50.00 | $1.00 | text, vision, tools | — | 2026-11-19 | [source](https://developers.openai.com/api/docs/models) |
| openai | `gpt-6.1-sol` | 1.05M | $2.00 | $10.00 | $0.10 | text, vision, tools | — | 2026-11-19 | [source](https://developers.openai.com/api/docs/models) |
| openai | `gpt-6-luna` | 1.05M | $0.10 | $0.50 | — | text, vision, tools | — | 2026-10-19 | [source](https://developers.openai.com/api/docs/models) |
| anthropic | `claude-opus-5-5` | 1M | $4.00 | $20.00 | $0.20 | text, vision, tools | — | 2026-11-19 | [source](https://platform.claude.com/docs/en/about-claude/models/overview) |
| anthropic | `claude-sonnet-5-5` | 1M | $2.00 | $10.00 | $0.10 | text, vision, tools | — | 2026-11-19 | [source](https://platform.claude.com/docs/en/about-claude/models/overview) |
| anthropic | `claude-haiku-5-5` | 1M | $0.10 | $0.50 | $0.010 | text, vision, tools | — | 2026-11-19 | [source](https://platform.claude.com/docs/en/about-claude/models/overview) |
| google | `gemini-4-argon` | 1.05M | $4.00 | $20.00 | $0.20 | text, vision, tools | — | 2026-11-21 | [source](https://cloud.google.com/vertex-ai/generative-ai/pricing) |
| google | `gemini-3.8-flash` | 1.05M | $0.75 | $3.75 | $0.075 | text, vision, tools | — | 2026-11-21 | [source](https://cloud.google.com/vertex-ai/generative-ai/pricing) |
| google | `gemini-3.5-flash-lite` | 1.05M | $0.30 | $2.50 | $0.030 | text, vision, tools | — | 2026-11-21 | [source](https://cloud.google.com/vertex-ai/generative-ai/pricing) |
| deepseek | `deepseek-flash` | 1M | $0.30 | $1.20 | — | text, vision, tools | — | 2026-10-19 | [source](https://api-docs.deepseek.com/quick_start/pricing) |
| deepseek | `deepseek-v4-pro` | 1M | $1.32 | $3.96 | — | text, tools | — | 2026-10-19 | [source](https://api-docs.deepseek.com/quick_start/pricing) |
| xai | `grok-4.7` | 500k | $2.00 | $6.00 | $0.50 | text, vision, tools | — | 2026-11-21 | [source](https://docs.x.ai/docs/models) |
| groq | `groq/gpt-oss-120b` | 131k | $0.15 | $0.60 | — | text | — | 2026-10-19 | [source](https://console.groq.com/docs/models) |
| mistral | `mistral-large-4` | 1M | $0.70 | $2.10 | $0.070 | text, vision, tools | — | 2026-11-21 | [source](https://docs.mistral.ai/models/mistral-large-4-0) |
| mistral | `mistral-medium-3-5` | 256k | $1.50 | $7.50 | — | text, vision, tools | 2027-04-30 | 2026-10-22 | [source](https://docs.mistral.ai/models/mistral-medium-3-5-26-04) |
| mistral | `mistral-small-2603` | 256k | $0.15 | $0.60 | — | text, tools | — | 2026-10-22 | [source](https://docs.mistral.ai/models/mistral-small-4-0-26-03) |
| mistral | `codestral-2508` | 128k | $0.30 | $0.90 | — | text | — | 2026-10-22 | [source](https://docs.mistral.ai/models/codestral-25-08) |
| groq | `groq/gpt-oss-20b` | 131k | $0.075 | $0.30 | — | text | — | 2026-10-22 | [source](https://console.groq.com/docs/models) |
| amazon | `nova-2-lite` | 1M | $0.30 | $2.50 | $0.075 | text, vision | — | 2026-11-22 | AWS Price List |
| amazon | `nova-2-lite-us` | 1M | $0.33 | $2.75 | $0.083 | text, vision | — | 2026-11-22 | AWS Price List |
| google | `gemini-3-flash-preview` | 1.05M | $0.50 | $3.00 | $0.050 | text, vision, tools | — | 2026-11-19 | [source](https://ai.google.dev/gemini-api/docs/pricing) |

*Notes: Cached input shows `—` when the provider has not published a standard-tier cached price. DeepSeek rates are peak-hour list rates (off-peak is half). Long-prompt tier prices (e.g., `claude-haiku-5-5` >100k tokens, `grok-4.7` ≥200k tokens) are included in `models.json`.*

---

## Upcoming Scheduled Price Changes

| Effective Date | Provider | Model | Input Change | Output Change | Cached Input |
|---|---|---|---:|---:|---:|
| `2027-01-01` | google | `gemini-3.8-flash` | $0.75 → $1.50 | $3.75 → $7.50 | $0.15 |

---

## Model Retirement & Deprecation Calendar

| Retires On | Status | Provider | Model | Replacement | Source |
|---|---|---|---|---|---|
| `2025-10-27` | retired | openai | `o1-mini` | `o4-mini` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2025-10-28` | retired | anthropic | `claude-3-5-sonnet-20240620` | `claude-sonnet-5-5` | [source](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| `2025-10-28` | retired | anthropic | `claude-3-5-sonnet-20241022` | `claude-sonnet-5-5` | [source](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| `2026-01-05` | retired | anthropic | `claude-3-opus-20240229` | `claude-opus-4-8` | [source](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| `2026-02-19` | retired | anthropic | `claude-3-5-haiku-20241022` | `claude-haiku-4-5-20251001` | [source](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| `2026-02-19` | retired | anthropic | `claude-3-7-sonnet-20250219` | `claude-sonnet-5-5` | [source](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| `2026-06-01` | retired | google | `gemini-2.0-flash` | `gemini-3.6-flash` | [source](https://ai.google.dev/gemini-api/docs/deprecations) |
| `2026-06-01` | retired | google | `gemini-2.0-flash-001` | `gemini-3.6-flash` | [source](https://ai.google.dev/gemini-api/docs/deprecations) |
| `2026-10-23` | retired | openai | `gpt-4o-2024-05-13` | `gpt-5.6-sol` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2026-10-23` | retired | openai | `o1` | `gpt-5.6-sol` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2026-10-23` | retired | openai | `o1-2024-12-17` | `gpt-5.6-sol` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2026-10-23` | retired | openai | `o1-pro` | `gpt-5.6-sol` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2026-10-23` | retired | openai | `o3-mini` | `gpt-5.6-sol` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2026-10-23` | retired | openai | `o3-mini-2025-01-31` | `gpt-5.6-sol` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2027-01-14` | retiring | openai | `gpt-4o-2024-08-06` | `gpt-6-luna` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2027-01-14` | retiring | openai | `gpt-4o-2024-11-20` | `gpt-6-luna` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2027-01-14` | retiring | openai | `gpt-4o-mini-2024-07-18` | `gpt-6-luna` | [source](https://developers.openai.com/api/docs/deprecations/index.html) |
| `2027-04-30` | retiring | mistral | `mistral-medium-3-5` | — | [source](https://docs.mistral.ai/models/mistral-medium-3-5-26-04) |

---

## Usage Examples

### Fetch directly in scripts or CI
```bash
curl -sL https://raw.githubusercontent.com/korajesh73/verified-ai-model-catalog/main/retirements.json | jq '.retirements[] | select(.status=="retiring")'
```

### Open in Excel / Google Sheets / BigQuery
Download [`models.csv`](models.csv) directly for FinOps cost modeling and spend reconciliation.

### Automate deprecation warnings & token savings in production
[MinTK](https://mintk.io/) reads this catalog inside a single static Go binary (`CGO_ENABLED=0`, zero third-party deps) to:
- emit `X-MinTK-Model-Warning` before a model your app calls is retired,
- compact JSON tool outputs losslessly (verified round-trip),
- align Anthropic prompt caching and track cached-token spend across OpenAI, Anthropic, Gemini, Vertex AI, Bedrock, and Azure.

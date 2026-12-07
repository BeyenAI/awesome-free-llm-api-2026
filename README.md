# Awesome Free LLM APIs (Dec 2026 Verified)

> Audited reference of **active free LLM API tiers**, **data-training privacy rules**, **credit-card requirements**, and **2026 shutdowns/changes**.
>
> **Interactive Tools on [FindAITier](https://findaitier.com/):**
> - **[Interactive RPD Matcher & Full Directory](https://findaitier.com/)** — Filter by daily request volume, tool calling, and card-free access
> - **[No-Credit-Card APIs Only](https://findaitier.com/?filter=no-card)** — 7 providers that do not require a payment card
> - **[No-Training / Privacy-Safe APIs Only](https://findaitier.com/?filter=privacy-safe)** — Providers that do not train on free-tier API prompts
> - **[Claude Code Free API & `ANTHROPIC_BASE_URL` Generator](https://findaitier.com/claude-code-free-api/)** — Zero-proxy OpenRouter setup + multi-provider LiteLLM fallback YAML
> - **[OpenCode Free Models & `opencode.json` Generator](https://findaitier.com/opencode-free-models/)** — One-click BYOK fallback config for OpenCode
> - **[Cline, Roo Code & Kilo Code Free Models](https://findaitier.com/cline-free-models/)** — Context window, 8K TPM gotchas, and Base URL configurator
> - **[Free AI & Cloud Credits for Students](https://findaitier.com/free-ai-for-students/)** — `.edu`, GitHub Student Pack, and auto-renew warnings
>
> **Pure-Frontend Coding Agent Config & Cost Tools (100% Browser-Local):**
> - **[`AGENTS.md` Generator & Codex 32 KiB Linter](https://findaitier.com/agents-md-generator/)** — Auto-detect stack from `package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` and export monorepo `.zip`
> - **[`SKILL.md` Builder & YAML Frontmatter Validator](https://findaitier.com/skill-md-generator/)** — Visual Agent Skills packager (`SKILL.md` + `scripts/` + `references/` `.zip`)
> - **[`CLAUDE.md` Generator & 0–100 Auditor](https://findaitier.com/claude-md-generator/)** — `@path` imports, `CLAUDE.local.md` splitter, and deterministic instruction linter
> - **[Cursor `.mdc` Rules Generator & `.cursorrules` Splitter](https://findaitier.com/cursor-rules-generator/)** — Migrate legacy `.cursorrules` to `.cursor/rules/*.mdc` with `globs` & `alwaysApply`
> - **[Multi-Client MCP Config Generator (6 Clients)](https://findaitier.com/mcp-config-generator/)** — Convert across Claude Code/Desktop, VS Code `.vscode/mcp.json`, OpenAI Codex CLI TOML, Cursor, and Windsurf
> - **[Claude Code Cost Calculator & Local JSONL Analyzer](https://findaitier.com/claude-code-cost-calculator/)** — API prompt-cache rates vs Pro `$20` / Max 5x `$100` / Max 20x `$200` + offline `~/.claude/projects/**/*.jsonl` parser
> - **[`AGENTS.md` vs `CLAUDE.md` vs `.cursor/rules` Matrix & Converter](https://findaitier.com/agents-md-vs-claude-md/)** — 2026 spec comparison and bidirectional repo bundle exporter
> - **[LLM & Agent Context (`/llms.txt`)](https://findaitier.com/llms.txt)** · **[Full Structured Markdown (`/llms-full.txt`)](https://findaitier.com/llms-full.txt)**

*Last verified: 2026-12-06 · Structured JSON datasets included in [`data/providers.json`](data/providers.json) and [`data/opencode.json`](data/opencode.json).*

---

## 1. Active Free LLM API Providers (No Credit Card)

| Provider | Free Tier Type | Rate Limits (Verified Dec 2026) | Phone SMS? | Trains on Free Prompts? | OpenAI-Compatible Base URL | Docs |
| --- | --- | --- | --- | --- | --- | --- |
| **Google AI Studio (Gemini)** | Permanent Daily Quota | Free tier on `gemini-4-hydrogen`, `gemini-3.8-flash`, `gemini-3.5-flash-lite` (per-project RPM/TPM/RPD in AI Studio) | No | **Yes** (Unpaid tier outside EEA/UK/CH) | `https://generativelanguage.googleapis.com/v1beta/openai/` | [Docs](https://ai.google.dev/gemini-api/docs/rate-limits) |
| **Groq Cloud** | Permanent Daily Quota | `30 RPM · 1,000 RPD · 8K TPM · 200K TPD` (`openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3.8-27b`) | No | **No** | `https://api.groq.com/openai/v1` | [Docs](https://console.groq.com/docs/rate-limits) |
| **OpenRouter (`:free`)** | Permanent Daily Quota | `20 RPM · 50 RPD` (`<10` credits purchased all time) or `1,000 RPD` (`>=10` credits purchased all time) | No | **Varies** (Many `:free` upstream providers log prompts) | `https://openrouter.ai/api/v1` | [Docs](https://openrouter.ai/docs/api-reference/limits) |
| **Cloudflare Workers AI** | Permanent Daily Compute | `10,000 Neurons/day` on Workers Free (resets 00:00 UTC) | No | **No** | `https://api.cloudflare.com/client/v4/accounts/{ACCOUNT_ID}/ai/v1` | [Docs](https://developers.cloudflare.com/workers-ai/platform/pricing/) |
| **Cohere (Trial Key)** | Permanent Monthly Trial | `20 RPM` (Chat) · `1,000 calls/month` total (non-commercial) | No | Non-commercial eval | `https://api.cohere.ai/compatibility/v1` | [Docs](https://docs.cohere.com/docs/rate-limits) |
| **SambaNova Cloud** | Permanent Daily Quota | `20 RPM · 20 RPD · 200K TPD` (`gpt-oss-120b`, `gemma-4-31B-it`) | No | **No** (Zero data retention) | `https://api.sambanova.ai/v1` | [Docs](https://docs.sambanova.ai/docs/en/models/rate-limits) |
| **NVIDIA NIM** | One-Time Starter Credits | `1,000 Starter Credits` · `~40 RPM` prototyping cap | **Yes** | **No** | `https://integrate.api.nvidia.com/v1` | [Docs](https://build.nvidia.com/) |

> Need to filter only **no-training** or **tool-calling** endpoints? Use the **[Privacy-Safe Filter](https://findaitier.com/?filter=privacy-safe)** or **[No-Card Filter](https://findaitier.com/?filter=no-card)**.

---

## 2. 2026 Retired or Card-Gated Traps (Avoid Stale Guides)

Many older blog posts and directories still list these as "card-free permanent free APIs"—all three changed in 2026:

| Provider | Current Status (Dec 2026) | What Changed | Reference |
| --- | --- | --- | --- |
| **Mistral La Plateforme** | **Free API Removed** | Free mode now covers Vibe & Studio only; API requests return `HTTP 402` (code `2314`) without prepaid credits or Pro/Education/Team. | [Mistral Docs](https://docs.mistral.ai/admin/billing-usage/usage-limits) |
| **GitHub Models** | **Retired (July 30, 2026)** | Official playground, catalog, and `models.inference.ai.azure.com` free inference API permanently shut down. | [GitHub Docs](https://docs.github.com/en/github-models) |
| **Hugging Face Inference Providers** | **Free Credits Removed** | `$0.10/month` free inference credit allocation removed for free accounts; requires prepaid balance or PRO (`$9/mo`). | [HF Pricing](https://huggingface.co/docs/inference-providers/pricing) |
| **Cerebras Inference** | **Card-Gated Trial** | No longer offers a permanently card-free tier; requires a verified payment method for a 30-day `$5` trial (`5 RPM`). | [Cerebras Docs](https://inference-docs.cerebras.ai/) |

---

## 3. OpenCode / Coding Agent Free BYOK Fallback

Built-in OpenCode Zen free models enforce dynamic global caps (~200 requests per multi-hour window) and show `"Free usage limit reached"` when saturated. You can add external free API keys (BYOK) in `~/.config/opencode/opencode.json` to keep coding for `$0`.

Generate a tailored config in seconds with the **[OpenCode Free Models Config Generator](https://findaitier.com/opencode-free-models/)**, or use [`data/opencode.json`](data/opencode.json) as a reference.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "google": {
      "options": {
        "apiKey": "{env:GEMINI_API_KEY}"
      }
    },
    "groq": {
      "options": {
        "apiKey": "{env:GROQ_API_KEY}"
      }
    },
    "openrouter": {
      "options": {
        "apiKey": "{env:OPENROUTER_API_KEY}"
      }
    }
  }
}
```

---

## 4. Free AI & Cloud Credits for Students

Looking for `.edu` / GitHub Student Pack / GPU notebook perks without surprise auto-charges? See the full audit at **[Free AI for Students](https://findaitier.com/free-ai-for-students/)** (including `no-card` and `no-student-id` filters).

---

## 5. Free Coding Agent Config Generators & Cost Tools (2026 Specs)

| Tool | Target Spec / Client | Key Capability | Live Tool |
| --- | --- | --- | --- |
| **`AGENTS.md` Generator** | OpenAI Codex, Cursor, Cline, Roo Code, Windsurf | Parses `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`; enforces 32 KiB Codex budget | [Open Tool](https://findaitier.com/agents-md-generator/) |
| **`SKILL.md` Builder** | Claude Code, Codex, Antigravity Agent Skills | Validates YAML frontmatter (`name`, `description`) and exports `SKILL.md` `.zip` bundle | [Open Tool](https://findaitier.com/skill-md-generator/) |
| **`CLAUDE.md` Auditor** | Claude Code (`CLAUDE.md` & `CLAUDE.local.md`) | Deterministic 0–100 score, `@path` import builder, and 1-click secret/filler sanitizer | [Open Tool](https://findaitier.com/claude-md-generator/) |
| **Cursor `.mdc` Splitter** | Cursor IDE (`.cursor/rules/*.mdc`) | Splits monolithic `.cursorrules` into scoped `.mdc` files with YAML frontmatter | [Open Tool](https://findaitier.com/cursor-rules-generator/) |
| **MCP Config Generator** | Claude Code/Desktop, VS Code, Codex CLI, Cursor, Windsurf | Converts between `mcpServers` JSON, VS Code `"servers"`/`"inputs"`, and Codex `[mcp_servers.*]` TOML | [Open Tool](https://findaitier.com/mcp-config-generator/) |
| **Claude Code Cost Calculator** | Anthropic API vs Pro `$20` / Max 5x `$100` / Max 20x `$200` | Simulates prompt-cache read/write costs + 100% offline `~/.claude/projects/**/*.jsonl` analyzer | [Open Tool](https://findaitier.com/claude-code-cost-calculator/) |
| **`AGENTS.md` vs `CLAUDE.md`** | Cross-Agent Spec Comparison & Converter | Side-by-side 2026 rule matrix and 1-click bidirectional repo `.zip` converter | [Open Tool](https://findaitier.com/agents-md-vs-claude-md/) |

---

## Contributing & Verification

Notice a rate-limit change or a new permanent free tier? Open an issue or PR updating [`data/providers.json`](data/providers.json) with a link to official vendor documentation.

*Maintained alongside [FindAITier](https://findaitier.com/) — independent directory of verified Free LLM APIs.*

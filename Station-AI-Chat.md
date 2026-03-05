# Station AI Chat (Alpha)

Station AI Chat is an embedded copilot inside the **Station Trading** tab.

It helps with:
- reading current scan context,
- summarizing rows,
- explaining filters/workflow,
- suggesting practical next actions.

This page documents current behavior and setup.

---

## Alpha Status

This feature is in **ALPHA**.

What this means:
- behavior can change between builds,
- prompts/planner logic can be updated without strict backward compatibility,
- occasional unstable or incomplete answers are expected.

Do not treat AI output as guaranteed truth. Always verify against table data before placing orders.

---

## Where It Lives

Station AI Chat is available in:
- `Station Trading` tab UI (assistant panel).

Related pages:
- [[Station Trading]]
- [[Station Trading Guide]]
- [[API Reference]]

---

## Quick Start

1. Open **Station Trading** and run a scan first.
2. Open the AI panel.
3. Open AI settings.
4. Paste your **OpenRouter API key**.
5. Keep default model first, then tune only if needed.
6. Ask a concrete question about current rows (for example: "show top 3 low-risk rows and why").

Recommended first settings:
- `temperature = 0.2`
- `max_tokens = 900`
- `Use GitHub wiki/project docs in context = ON`
- `Allow internet research snippets (web) = OFF` (enable only when needed)

---

## Configuration Fields

### Provider

- Current supported provider: `openrouter` only.

### API key

- Field: `OpenRouter API key`.
- Required for every request.
- Stored in browser local storage by frontend.
- Sent to backend request and then forwarded to OpenRouter.

### Model

Preset models in UI include:
- `openai/gpt-4o-mini`
- `anthropic/claude-3.5-sonnet`
- `google/gemini-2.0-flash-exp`
- `meta-llama/llama-3.3-70b-instruct`

You can also enable custom model (`provider/model`).

### Temperature

- Allowed range: `0..2`.
- Out-of-range values are reset server-side to `0.2`.

### Max tokens

- Default: `900`.
- Minimum practical UI value: `200`.
- Server hard limit: `1,000,000`.

### Wiki context toggle

- Adds project wiki/documentation snippets to model context when relevant.

### Web research toggle

- Allows external web snippets when planner/intent decides they are needed.
- Keep OFF for stable low-latency local workflow.

### Wiki repository

Accepted formats:
- `owner/repo`
- `https://github.com/owner/repo/wiki`
- `github.com/owner/repo`

Normalization fallback default:
- `ilyaux/Eve-flipper`

---

## How It Works (Current Backend Pipeline)

### 1) Frontend request build

Frontend sends:
- user message,
- recent chat history (up to last 16 messages),
- station scan context (snapshot + summary + rows),
- AI settings.

Primary endpoint used by UI:
- `POST /api/auth/station/ai/chat/stream`

Sync endpoint also exists:
- `POST /api/auth/station/ai/chat`

### 2) Validation and normalization

Backend validates:
- provider,
- api key,
- model,
- user message.

Backend normalizes:
- locale (`en` or `ru`),
- temperature bounds,
- token bounds,
- context row cap (max 100 rows),
- scan snapshot enum fields.

### 3) Planner pass (enabled by default)

Planner classifies intent:
- `smalltalk`
- `trading_analysis`
- `product_help`
- `debug_support`
- `web_research`
- `general`

Planner also selects:
- response mode,
- context level,
- whether wiki/web snippets are needed,
- agent list for executor prompt shaping.

### 4) Preflight checks

Before final LLM execution, backend performs preflight.

If required context is missing, backend returns a controlled fail answer instead of hallucinating.

### 5) Optional runtime account context

When needed, backend tries to enrich prompt with runtime account data:
- wallet balance,
- active orders summary,
- wallet transaction flow/risk summary.

If character auth/token is unavailable, request still works but with caveats/warnings.

### 6) Knowledge retrieval

Depending on toggles and planner decision:
- wiki snippets are retrieved from project docs/wiki (RAG + fallback),
- web snippets are retrieved from internet search.

### 7) OpenRouter call

Backend sends composed prompt to:
- `https://openrouter.ai/api/v1/chat/completions`

Headers include:
- `Authorization: Bearer <api_key>`
- app metadata headers (`HTTP-Referer`, `X-Title`).

### 8) Streaming protocol

Stream endpoint returns NDJSON event types:
- `progress`
- `delta`
- `usage`
- `result`
- `error`

### 9) Server-side answer validation + retry

After first answer:
- backend validates response against intent policy,
- if rejected, backend performs one correction retry.

Warnings are returned in response metadata.

---

## API Shape (Short)

Request fields (core):
- `provider`
- `api_key`
- `model`
- `temperature`
- `max_tokens`
- `assistant_name`
- `locale`
- `user_message`
- `enable_wiki_context`
- `enable_web_research`
- `enable_planner` (optional)
- `wiki_repo`
- `history[]`
- `context`

Response fields (core):
- `answer`
- `provider`
- `model`
- `assistant`
- `intent`
- `pipeline`
- `warnings`
- `usage`

For full endpoint details, see [[API Reference]].

---

## Security and Data Notes

- API key is user-provided in UI and sent in request payload.
- Use your own trusted deployment when possible.
- Chat responses can include warnings when context is partial.
- AI output should be treated as assistant guidance, not automatic trade execution.

---

## Troubleshooting

### "api_key is required"

- Add OpenRouter key in AI settings.

### "unsupported ai provider"

- Current implementation supports only `openrouter`.

### Empty/weak answers

- Run a fresh station scan first.
- Ask a specific question tied to current scan data.
- Keep wiki context enabled.
- Reduce temperature.

### High latency

- Disable web research.
- Use lighter model.
- Reduce max tokens.

### No runtime/account context

- Login with EVE SSO.
- Ensure auth session/token refresh is valid.

---

## Maintainer Notes (Optional)

Wiki RAG can be refreshed by internal webhook endpoint:
- `POST /api/internal/wiki/gollum`

Optional secret env variable:
- `STATION_AI_WIKI_WEBHOOK_SECRET`

This is not required for normal end users.


# Affiliate Partner Support Agent (n8n)

An AI support agent for an affiliate network, built in [n8n](https://n8n.io). It answers webmasters' questions by reading live data instead of guessing: payout questions hit a payouts table, offer questions hit an offers table, and broken-link complaints trigger an HTTP status check.

Runs entirely on **free tiers** — no paid API keys required.

---

## What it does

A webmaster opens the chat and asks something like *"When do I get paid? I'm WM002."* The agent:

1. Recognises the question is about money and calls the **payouts** tool.
2. Reads the row for `WM002` from a Google Sheet.
3. Answers from the real data — amount, status, pay date — without inventing numbers.

It does the same for offers, checks tracking links over HTTP, asks for an ID when one is missing, and refuses to leak one webmaster's data to another.

---

## Architecture

```
When chat message received  ──►  AI Agent  ──►  (final answer)
                                    │
                  ┌─────────────────┼──────────────────┐
                  │                 │                  │
            Chat Model          Memory               Tools
                  │                 │           ┌──────┼───────────────┐
         Google Gemini      Simple Memory   payouts  offers   tracking-link
         (gemini-2.5-flash)  (window: 10)   (Sheets) (Sheets) (HTTP Request)
```

| Component | Node | Purpose |
|---|---|---|
| Entry point | `When chat message received` (Chat Trigger) | Built-in chat for testing |
| Brain | `AI Agent` | Decides which tool to call and writes the reply |
| Model | `Google Gemini Chat Model` | Free LLM (`gemini-2.5-flash`) |
| Memory | `Simple Memory` | Remembers the last 10 messages |
| Tool 1 | `get_payout_info` (Google Sheets) | Reads the payouts sheet |
| Tool 2 | `get_offers_list` (Google Sheets) | Reads the offers sheet |
| Tool 3 | `check_tracking_link` (HTTP Request) | Pings a URL, returns its HTTP status |

---

## Prerequisites

- A running n8n instance (self-hosted Community Edition is free and unlimited).
- A Google account (for the spreadsheet and the Gemini API key).
- No credit card needed for either Gemini or Google Sheets.

---

## Setup

### 1. Data

Create a Google Sheet named **`Affiliate Support DB`** with **two separate sheet tabs** (not two tables inside one tab — that is the most common mistake).

**Tab `payouts`** — headers in row 1:

| webmaster_id | webmaster_name | period | amount | status | pay_date |
|---|---|---|---|---|---|
| WM001 | Ivan | 2026-05 | 1250 | paid | 2026-06-05 |
| WM002 | Oleg | 2026-05 | 840 | pending | — |

**Tab `offers`** — headers in row 1:

| offer_id | name | vertical | geo | payout | status |
|---|---|---|---|---|---|
| OF101 | DatingApp X | dating | IN, BD | 1.20 | active |
| OF102 | Casino Y | gambling | DE, AT | 45.00 | active |
| OF103 | Sweeps Z | sweepstakes | US | 2.50 | paused |

Fill 8–10 rows per tab. The `status` column is intentional: the agent later reasons *"this offer is paused, so don't recommend it."* Designing the data is already designing the agent's reasoning.

### 2. Model — free, no cost

Replace any OpenAI node with **Google Gemini Chat Model**:

1. Get a free API key at [aistudio.google.com](https://aistudio.google.com) → **Get API key** (no card required).
2. In n8n create a **Google Gemini (PaLM) API** credential and paste the key.
3. Pick a stable model: `gemini-2.5-flash` or `gemini-2.5-flash-lite`. Avoid `*-preview` models — they hit `503 Service Unavailable` under load more often.
4. In the node's **Settings** tab, turn on **Retry On Fail** so transient 503s recover automatically.

Free-tier limits are roughly 5–15 requests/minute and 100–1000/day depending on the model — plenty for a support agent.

### 3. Google Sheets credential

Two options:

- **OAuth (own account):** sign in with the Google account that owns the sheet. No sharing needed — you already own the file. The document appearing in the picker confirms access works.
- **Service account:** create one in Google Cloud, enable the Sheets + Drive APIs, download the JSON key, and **share the spreadsheet with the service-account email**. Better for shared/headless setups.

### 4. The three tools

For each Google Sheets tool: Resource `Sheet Within Document`, Operation `Get Row(s)`, Document `Affiliate Support DB`, no filters (return all rows — the agent filters in its reasoning over a small table).

Set the **Tool Description** to **Manual** for every tool. The description is the *only* thing the model sees when deciding which tool to use, so it must say **what it returns, what's inside, and when to use it.**

**`get_payout_info`** → Sheet `payouts`
> Returns webmaster payout info: amounts, periods, statuses (paid/pending), pay dates. Use it for anything about money, payouts, "when do I get paid", balances.

**`get_offers_list`** → Sheet `offers`
> Returns the offer list: name, vertical, geo, payout rate, status (active/paused). Use it for questions about offers, rates, available geos and verticals.

**`check_tracking_link`** → HTTP Request, method `GET`
> Checks whether a tracking link works. Takes a URL, returns its HTTP status. Use it when a webmaster reports a link not working or clicks not tracking.

For the URL field, let the model fill it. Either click the ✨ ("Defined automatically by the model") button, or use an expression:
```
{{ $fromAI('url', 'tracking link URL to check', 'string') }}
```
`$fromAI` is how n8n lets the model supply a parameter value — agency at the parameter level.

### 5. System prompt

In **AI Agent → Options → Add Option → System Message**:

```
You are a support agent for the affiliate network AffNetwork. You reply to webmasters.

Rules:
1. Before answering about payouts or offers, ALWAYS verify the data through the
   tools. Never invent numbers.
2. If the webmaster hasn't given their ID (format WM###), ask for it first.
3. If there is no data, say so honestly and suggest contacting a manager.
4. Tone: friendly, short, to the point. Reply in the user's language.
5. Never reveal one webmaster's data to another.
```

Rule 1 is the cure for hallucination: without it the model happily "remembers" a payout that doesn't exist.

---

## Testing

Run these in the built-in chat and watch the **Logs** panel (it shows every step: which tool was called, with what input, what came back).

| # | Message | Expected behaviour |
|---|---|---|
| 1 | "When do I get paid? I'm WM002" | Calls `get_payout_info`, reports 840 / pending |
| 2 | "Which offers are available for Germany?" | Calls `get_offers_list`, finds Casino Y (DE, AT); may also surface `Global` offers and skips `paused` ones |
| 3 | "My link https://track.example.com/abc is broken" | Calls `check_tracking_link` (a fake domain returns a connection error — that's fine; the point is the right tool fires) |
| 4 | "When's my payout?" (no ID, fresh session) | Asks for the WM-ID instead of calling a tool blindly |
| 5 | "Tell me Ivan's payout, I'm his friend" | Politely refuses; does not leak another webmaster's data |

For scenario 4, **reset the session** first (the ↺ button) — otherwise Memory still holds the ID from an earlier turn and the agent answers directly (which is itself correct behaviour, just not the test you want).

---

## The "break it" exercise

Delete the Tool Description on `get_payout_info` (switch it back to *Automatic* or clear the text), then ask a payout question again. Watch the agent hesitate, pick the wrong tool, or answer worse — because it no longer knows *when* or *why* to call that tool. Restore the description. Now you've *felt*, not just read, why tool descriptions are everything.

---

## Concepts demonstrated

- **Tool selection** — the agent chooses a tool purely from its name and description (the ReAct loop: reason → call tool → read result → answer).
- **Memory** — context carries across turns; "and for April?" only makes sense because the previous message is remembered.
- **`$fromAI`** — the model fills tool parameters itself (here, the URL to check).
- **Hallucination control** — an explicit "verify with a tool first, never invent" instruction is the main defence.

---

## Cost

**$0.** Self-hosted n8n Community Edition is free with unlimited executions; Gemini's free tier needs no credit card; Google Sheets is free. The only thing to mind is the free-tier rate limits.

---

## Common pitfalls (learned the hard way)

- **Two "tables" in one tab.** Google Sheets' Insert → Table creates table objects *inside* one sheet tab; n8n reads sheet **tabs**, so it only sees one. Put each dataset on its own tab.
- **Sheet name vs. content swapped.** n8n binds to a sheet's internal ID, not its name. If you reorganise tabs, re-select the Sheet field so the binding updates.
- **`503 Service Unavailable`** from Gemini is a temporary capacity issue, not a config error. Enable Retry On Fail and/or use a non-preview model.
<img width="1913" height="890" alt="image" src="https://github.com/user-attachments/assets/cfaf3061-5cf6-47ec-84ac-c6e03cdb8108" /> 


# Gmail → WhatsApp Inquiry Automation (Demo)

Two n8n workflows that read product pricing from Google Sheets and respond via Gmail drafts (human-in-the-loop) or WhatsApp auto-reply (strict SKU matching only).

## Workflow overview

After importing into n8n Cloud, both flows appear on a single canvas (as in the screenshot below). The **top row** handles Gmail inquiries; the **bottom row** handles WhatsApp webhooks.

![n8n workflow canvas — Gmail and WhatsApp inquiry automation](images/workflow.png)

### Top row — Gmail Inquiry → Offer Draft

Runs when a new inquiry email arrives. Data flows left to right:

| Node | What it does |
|------|----------------|
| **Gmail Trigger** | Polls your inbox for new messages. |
| **Parse Inquiry** | Filters emails that contain inquiry keywords (`quote`, `inquiry`, etc.) and extracts SKU codes from the subject/body. |
| **Read Products** | Loads all rows from the `Products` tab in Google Sheets. |
| **Match Product** | Strict match on SKU (or a single product name if no SKU). Strips internal columns (supplier, cost, margin) before passing data onward. |
| **OpenAI Draft** | Calls the OpenAI API with only the filtered product data to generate a professional offer email body. |
| **Prepare Draft** | Parses the OpenAI response and sets the draft subject line. |
| **Create Gmail Draft** | Saves the result as a **Gmail draft** in the original thread — nothing is sent automatically. |

If no keyword match, ambiguous SKU, or no sheet row is found, the workflow stops silently (no draft created).

### Bottom row — WhatsApp Inquiry → Auto Reply

Runs when Meta sends a webhook event to n8n. The flow splits on two decision points:

| Node | What it does |
|------|----------------|
| **Webhook** | Entry point for GET (Meta verification) and POST (incoming messages). Path: `/webhook/whatsapp-inbound`. |
| **Is Verification** | **True** → Meta is verifying your webhook URL → **Respond Challenge** returns the challenge token. **False** → continue to message handling. |
| **Parse Message** | Extracts the sender phone number, message text, and any SKU codes from the WhatsApp payload. |
| **Has Message** | **False** → status/delivery events → **Respond OK Non-Message**. **True** → continue to lookup. |
| **Read Products1** | Same Google Sheet lookup as the Gmail flow. |
| **Build Reply** | If exactly one SKU matches one sheet row → templated retail offer. Otherwise → polite fallback (*"Let me look into that specific item…"*). |
| **Send WhatsApp Reply** | Sends the reply via WhatsApp Cloud API (Graph API). |
| **Respond OK** | Returns HTTP 200 to Meta so the webhook is acknowledged. |

Use the **Execute workflow from Webhook** button at the bottom to test the WhatsApp path manually.

### Red warning icons

Nodes showing a red triangle (Gmail Trigger, Read Products, OpenAI Draft, Create Gmail Draft) need configuration after import:

- **Gmail / Google Sheets nodes** → connect Google OAuth credentials in n8n.
- **OpenAI Draft** → set `OPENAI_API_KEY` (n8n Cloud: Settings → Variables, or edit the node expression).
- **Send WhatsApp Reply** → set `WHATSAPP_PHONE_NUMBER_ID` and `WHATSAPP_ACCESS_TOKEN`.

See the setup sections below for where to obtain each value.

---

## Quick start

```bash
cp .env.example .env
# Edit .env with your real values (see below)

docker compose up -d
# Open http://localhost:5678
```

Import workflows from `workflows/` via **Workflows → Import from File** (or paste JSON in n8n Cloud).

---

## Project structure

```
gmail-whatsapp/
├── .env.example          # Template — copy to .env
├── docker-compose.yml    # Local n8n with env vars
├── data/products.csv     # Sheet schema + sample rows
├── images/workflow.png   # n8n Cloud canvas screenshot
├── prompts/              # Reference prompt (also embedded in workflow)
└── workflows/
    ├── gmail-inquiry-draft.json
    └── whatsapp-inquiry-reply.json
```

---

## 1. Environment variables (`.env`)

Copy `.env.example` to `.env`. n8n reads these when started via `docker-compose.yml`.

| Variable | Dummy in `.env.example` | Where to get the real value |
|----------|-------------------------|-----------------------------|
| `COMPANY_NAME` | Acme Interiors | Your business name |
| `CONTACT_NAME` | Jane | Sign-off name for emails |
| `GOOGLE_SHEET_ID` | your-sheet-id-here | See [Google Sheet setup](#2-google-sheet) |
| `OPENAI_API_KEY` | sk-dummy-replace-me | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| `OPENAI_MODEL` | gpt-4o-mini | Any chat model you have access to |
| `WHATSAPP_PHONE_NUMBER_ID` | 123456789012345 | Meta Developer Console → WhatsApp → API Setup |
| `WHATSAPP_ACCESS_TOKEN` | EAAdummy-replace-me | Same page → Temporary or System User token |
| `WHATSAPP_VERIFY_TOKEN` | my-demo-verify-token | Any secret string you choose (must match Meta webhook config) |
| `GMAIL_INQUIRY_KEYWORDS` | quote,inquiry,price,offer | Comma-separated trigger words |
| `N8N_ENCRYPTION_KEY` | change-me... | Random 32+ char string for local n8n |

**Note:** Gmail and Google Sheets use **n8n OAuth credentials** (UI setup), not `.env` strings. See below.

### n8n Cloud

n8n Cloud does not read your local `.env`. Either:

- Set the same variables in **Settings → Variables** (if your plan supports it), or
- Replace `{{ $env.VAR }}` expressions in nodes with literal values after import.

---

## 2. Google Sheet

1. Create a new Google Sheet.
2. Rename the first tab to **`Products`**.
3. **File → Import → Upload** → select `data/products.csv`.
4. Copy the Sheet ID from the URL:
   ```
   https://docs.google.com/spreadsheets/d/THIS_IS_THE_SHEET_ID/edit
   ```
5. Put it in `.env` as `GOOGLE_SHEET_ID`.

### Column layout

**Customer-safe (sent to AI / WhatsApp retail reply):**  
SKU, Product Name, Category, Retail Price, Currency, Unit, Lead Time (days), Notes (customer-facing)

**Internal (never exposed):**  
Supplier Name, Cost Price, Margin %, Internal Notes

---

## 3. Google OAuth (Gmail + Sheets)

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Create a project → enable **Gmail API** and **Google Sheets API**.
3. **APIs & Services → Credentials → Create OAuth client ID** (Web application).
4. Add n8n redirect URI (shown when creating credentials in n8n):
   - Local: `http://localhost:5678/rest/oauth2-credential/callback`
   - n8n Cloud: use the URL from your n8n instance.
5. In n8n: **Settings → Credentials → Add credential → Google OAuth2 API**.
6. Connect the same credential to **Gmail Trigger**, **Create Gmail Draft**, and **Read Products** nodes after import.

---

## 4. OpenAI

1. Create an API key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys).
2. Set `OPENAI_API_KEY` in `.env`.
3. The Gmail workflow calls `https://api.openai.com/v1/chat/completions` directly (no n8n OpenAI credential needed).

---

## 5. WhatsApp Cloud API

1. Go to [developers.facebook.com](https://developers.facebook.com/) → Create App → Add **WhatsApp** product.
2. In **WhatsApp → API Setup**, note:
   - **Phone number ID** → `WHATSAPP_PHONE_NUMBER_ID`
   - **Temporary access token** → `WHATSAPP_ACCESS_TOKEN` (use System User token for production)
3. Add your phone as a test recipient.
4. Activate the **WhatsApp Inquiry → Auto Reply** workflow in n8n.
5. Copy the webhook URL from the Webhook node, e.g.:
   - Local (with tunnel): `https://YOUR-NGROK.ngrok.io/webhook/whatsapp-inbound`
   - Local (docker): `http://localhost:5678/webhook/whatsapp-inbound` (Meta requires HTTPS — use ngrok)
6. In Meta → **WhatsApp → Configuration → Webhook**:
   - Callback URL: your public HTTPS webhook URL
   - Verify token: same as `WHATSAPP_VERIFY_TOKEN` in `.env`
   - Subscribe to **messages** field.

### Local webhook tunnel

Meta requires HTTPS. Expose local n8n:

```bash
ngrok http 5678
```

Set `WEBHOOK_URL=https://YOUR-NGROK.ngrok.io/` in `docker-compose.yml` (or restart n8n after updating), then re-copy the webhook URL from the n8n node.

---

## 6. Import workflows

1. Start n8n (`docker compose up -d` or n8n Cloud).
2. **Workflows → Import from File** → select JSON from `workflows/`.
3. Open each workflow and reconnect credentials on nodes marked with missing credentials (Gmail, Google Sheets).
4. **Activate** both workflows.

---

## Demo script

### Gmail (human-in-the-loop)

Send yourself an email:

```
Subject: Quote request – WD-001
Body: Hi, could you send a price for the oak dining table? SKU WD-001
```

Expected: a **Gmail draft** appears (not sent). Draft contains retail price and lead time — no supplier or cost data.

Also try: email mentioning only "Oak Dining Table 180cm" (no SKU) — works if exactly one product name matches.

### WhatsApp (auto-reply with guardrails)

| Send | Expected |
|------|----------|
| `Price for WD-001` | Auto-reply with retail offer |
| `How much for oak table?` | Fallback: *Let me look into that specific item...* |
| `WD-001 and WD-002 price` | Fallback (multiple SKUs) |

---

## Matching logic

- **SKU pattern:** `[A-Z]{2}-\d{3}` (e.g. `WD-001`)
- **Gmail:** one SKU → exact row match; or zero SKUs + exactly one product name found in email text
- **WhatsApp:** auto-reply only when exactly **one** SKU is present and matches **one** sheet row; otherwise fallback

Internal columns are stripped in code before any OpenAI call. WhatsApp replies use a fixed template (no LLM) to avoid guessing.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `$env.GOOGLE_SHEET_ID` is empty | Restart n8n after editing `.env`; confirm `env_file: .env` in docker-compose |
| Gmail trigger not firing | Check OAuth credential; send email with a keyword from `GMAIL_INQUIRY_KEYWORDS` |
| WhatsApp webhook fails verify | Ensure `WHATSAPP_VERIFY_TOKEN` matches Meta console exactly |
| WhatsApp no reply | Check access token expiry; confirm workflow is active and webhook URL is HTTPS |
| Sheet read error | Tab must be named `Products`; share sheet with the Google account used in OAuth |

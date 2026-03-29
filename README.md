# Faktury Automation

An n8n workflow that automates invoice creation in Fakturownia. It accepts invoice data from two sources — Google Sheets or Telegram — and creates the invoice automatically via the Fakturownia API.

---

## How it works

```
Google Sheets (new row)  ──┐
                           ├──► Normalize ──► Merge ──► GET last invoice
Telegram (message)       ──┘        │                        │
                                    │ (invalid)              ▼
                                    └──► Send error     Calculate next
                                         to user        invoice number
                                                              │
                                                              ▼
                                                     Merge + Build payload
                                                              │
                                                              ▼
                                               POST → Fakturownia API
```

### Trigger 1 — Google Sheets
The workflow polls the spreadsheet for new rows every minute. Expected column format:

| date | client | service | gross | vat |
|------|--------|---------|-------|-----|
| 2026-03-29 | Firma Sp. z o.o. | IT Services | 1230 | 23 |

### Trigger 2 — Telegram
Send the bot a message with each value on a new line:

```
29.03.2026
Firma Sp. z o.o. NIP 1234567890
Programming services
1230
23
```

If the format is invalid, the bot replies with a formatting guide.

### Invoice numbering
The workflow fetches the latest invoice from Fakturownia and automatically increments the number by 1. Supports both `N/YYYY` and `N/M/YYYY` formats.

### VAT rates
Accepted values: `23`, `8`, `0`, `zw`. Anything else defaults to `zw` (VAT-exempt).

---

## Requirements

- n8n (self-hosted or cloud)
- [Fakturownia](https://fakturownia.pl) account
- Google Sheets spreadsheet with the required columns
- Telegram Bot (created via [@BotFather](https://t.me/BotFather))

---

## Setup

### 1. Fakturownia
1. Log in to your Fakturownia account
2. Go to **Settings → Account settings → Integrations → API**
3. Copy your API token
4. Replace in the workflow file:
   - `YOUR_FAKTUROWNIA_SUBDOMAIN` → your subdomain (e.g. `mycompany`)
   - `YOUR_FAKTUROWNIA_API_TOKEN` → your API token

### 2. Google Sheets
1. Create a spreadsheet with columns: `date`, `client`, `service`, `gross`, `vat`
2. In n8n, add a **Google Sheets Trigger OAuth2 API** credential
3. In the **Google Sheets Trigger** node, select your spreadsheet
4. Replace `YOUR_GOOGLE_SHEET_ID` → the ID from your spreadsheet URL

### 3. Telegram Bot
1. Message [@BotFather](https://t.me/BotFather) → `/newbot` → copy the token
2. In n8n, add a **Telegram API** credential with that token
3. Connect the credential to both the **Telegram Trigger** and **Send a text message** nodes

### 4. Import into n8n
1. Open n8n → **Workflows → Import from file**
2. Upload `Faktury_Automation.json`
3. Fill in all placeholders and connect the credentials
4. Activate the workflow

---

## File structure

```
├── Faktury_Automation.json   # n8n workflow
└── README.md
```

---

## License

MIT

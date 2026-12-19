# Real Estate Lead Bot (n8n)

**The problem:** Property enquiries go cold fast. If an agent takes a few hours to reply, the buyer or tenant has often already contacted someone else.

**What this does:** It answers every new enquiry within about a minute, logs it, tells the agent, and follows up automatically if the lead goes quiet.

## How it works

1. A buyer or tenant fills in the enquiry form on the agency's website.
2. The lead is cleaned up, given an ID and logged in a Google Sheet.
3. Gemini (AI) writes a short, personal reply based on the property and the message. It is told not to invent prices or availability.
4. The reply is emailed to the lead straight away.
5. The agent gets an email alert with the lead's details and a copy of the reply.
6. The sheet is updated to "Replied".
7. Every hour, a second branch checks the sheet. Anyone who hasn't heard back in 48 hours gets a friendly follow-up, and the sheet is updated to "Followed up".

```
Website form → Clean lead → Google Sheet → AI reply → Email lead
                                                    → Alert agent
Every hour → Read sheet → 48h with no follow-up? → Send follow-up → Update sheet
```

## Tools

- **n8n** (self-hosted, free)
- **Google Sheets** as a simple CRM
- **Gmail** for replies and alerts
- **Google Gemini API** for the reply (free tier)

## Setup

1. In n8n, go to **Workflows → Import from file** and choose `real-estate-lead-bot.json`.
2. Create a Google Sheet with a tab called **Leads** and these column headers in row 1:
   `lead_id, received_at, name, email, phone, property, message, status, replied_at, followed_up_at`
3. Open the **Settings** node (and **Settings (follow-up)**) and fill in the agency name, agent name, agent email and sheet URL.
4. Connect credentials:
   - Gmail and Google Sheets: sign in with Google when n8n asks.
   - Gemini: get a free API key at aistudio.google.com, then create a **Query Auth** credential with name `key` and the API key as the value.
5. Open `lead-form.html`, paste your webhook's Production URL into it, and open it in a browser to send a test lead.
6. Turn the workflow on.

## Testing checklist

- [ ] Test lead appears in the sheet
- [ ] Reply email arrives within a minute and reads naturally
- [ ] Agent alert arrives
- [ ] Status changes to "Replied"
- [ ] Change a test row's `replied_at` to 3 days ago and run the follow-up branch: follow-up sends and status changes

## Notes

- The webhook needs a public URL. For testing on a laptop, start n8n with `npx n8n start --tunnel`.
- If Google renames the Gemini model, change `geminiModel` in the Settings node.
- WhatsApp alerts are possible but need the WhatsApp Business API, which isn't free. Email or Telegram alerts are free.

---
Built by Sa'eed Adams · [LinkedIn](https://www.linkedin.com/in/saeedadams)
